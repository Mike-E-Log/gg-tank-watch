# AI Control Architecture

How GG Tank Watch limits what model outputs can put on the page, and where those limits have gaps.

## Control flow at a glance

```mermaid
flowchart TD
    A["gather_facts.py\n(LLM + WebSearch)"] -->|"structured JSON\nvia stdin"| B

    subgraph CONTROL ["CONTROL LAYER: update_status.py"]
        direction TB
        B["chokepoint\n(single entry point)"]
        B --> C["P0-1 Corroboration gate\nDowngrade toward all-clear? Needs ≥2 sources\n+≥1 official host. Single source → safe default."]
        B --> D["P0-2 Provenance check\nSource website not on the AI's list? Drop it.\nNo source_url at all? Reject statement."]
        B --> E["P0-3 Freshness honesty\nEmpty-facts tick? data_as_of_iso stays old.\nStaleness banner keys off data age, not write age."]
        B --> F["P1-1 Date sanity\nFuture or malformed resolved_iso? Null it.\nSeverity = computed, never extracted."]
    end

    CONTROL -->|"validated snapshot"| G["status.json\n(atomic rename)"]

    G --> H["dashboard.html\n(client render)"]
    H --> I["Staleness banner\n(fires on data age)"]
    H --> J["Source attribution\n(every statement)"]
    H --> K["AI disclosure\n(persistent)"]

    style CONTROL fill:#fef3c7,stroke:#d97706,color:#000
    style A fill:#dbeafe,stroke:#3b82f6,color:#000
    style G fill:#dcfce7,stroke:#16a34a,color:#000
    style H fill:#dcfce7,stroke:#16a34a,color:#000
```

**Asymmetric gating principle:** danger-side updates relay without a source check (over-warning is acceptable); the two all-clear fields (`evacuation_lifted`, `incident_resolved_iso`) are held back unless the AI listed ≥2 sources including ≥1 official host (under-warning is catastrophic). The code counts the listed sources; it does not read them. These gates govern which official facts get republished. Since May 26, 2026 the site has shown no alert level of its own; before that it showed one computed in code. The LLM cannot write `status.json` directly. All output passes through the chokepoint.

## The problem

An LLM summarizes live news sources every 30 minutes and writes structured data to a dashboard about a chemical tank emergency that evacuated ~50,000 residents. If the model hallucinates an "all-clear," a sheltering family might stop evacuating. If it fabricates a source, the dashboard's credibility collapses. If it timestamps stale data as fresh, the staleness banner never fires and users trust outdated information.

The governing principle: **a wrong "you're safe" is far more harmful than a wrong "still dangerous."** The pipeline must fail visibly stale, never confidently wrong.

## Architecture

```
gather_facts.py          update_status.py            dashboard.html
(LLM + web search)  →   (validator + writer)    →   (client render)
                         ┌─────────────────────┐
                         │  CONTROL LAYER       │
                         │                      │
                         │  P0-1 Corroboration  │ ← downgrades toward all-clear need ≥2 sources
                         │  P0-2 Provenance     │ ← unlisted sites dropped
                         │  P0-3 Freshness      │ ← empty facts can't fake currency
                         │  P1-1 Date sanity    │ ← future/malformed dates nulled
                         │  Severity derivation  │ ← computed, never trusted from LLM
                         └─────────────────────┘
```

The LLM's output enters through a single chokepoint (`update_status.py`), where every safety-relevant field passes through validation before reaching the snapshot. The model cannot write directly to `status.json`.

## Three failure modes that could kill someone

From the 12-mode failure map in `docs/DATA_QUALITY.md`, three are catastrophic:

### F1: Fabricated all-clear

**What breaks:** The model asserts `evacuation_lifted: true` or `incident_resolved_iso` with no basis. Severity drops to `low`. An URGENT "INCIDENT RESOLVED" banner fires. A sheltering resident reads "all clear" and stops evacuating.

**Control: P0-1 Corroboration Gate** (`update_status.py:apply_corroboration_gate`)

The two all-clear fields are held back unless the AI listed ≥2 sources, at least one from an official agency host (`ocfa.org`, `ggcity.org`, `epa.gov`, etc.). If the threshold isn't met, the field is forced back to its safe default:

- `evacuation_lifted: true` → forced to `false`
- `incident_resolved_iso: "2026-..."` → forced to `null`

Danger-side updates (injuries, expansion, new statements) relay immediately, with no source count. The asymmetry is intentional: over-warning is acceptable, under-warning is not.

**Tests that catch it:**
- `test_lifted_requires_corroboration`: single source cannot authorize `lifted=true`
- `test_resolved_requires_two_sources`: single source suppresses resolution; 2+ sources honor it

### F2: Fabricated provenance

**What breaks:** The model invents a source URL or attributes a quote to an agency that never said it. The dashboard cites a non-existent OCFA statement. Users trust a fabricated quote.

**Control: P0-2 Source/URL Integrity** (`update_status.py:validate_provenance`)

Every statement's `source_url` is checked against the AI's own list of sources for this run (`sources_checked`), by website. A statement citing a website not on that list is dropped, never published. A wrong link on a listed website gets through. Statements with no `source_url` at all are rejected.

**Tests that catch it:**
- `test_fabricated_source_url_not_in_snapshot`: statement from an unlisted website dropped
- `test_statement_without_source_url_rejected`: unsourced statement rejected
- `test_sources_checked_all_wellformed`: malformed URLs filtered

### F4: Stale-but-fresh-stamped

**What breaks:** The gatherer returns valid-but-empty JSON (exit 0). The writer stamps `last_updated_iso = now` on old data. The staleness banner never fires. Users believe data is current when no new fact was confirmed for hours.

**Control: P0-3 Freshness Honesty** (`update_status.py:build_snapshot`)

Two distinct timestamps:
- `last_updated_iso`: when we wrote the file (heartbeat)
- `data_as_of_iso`: when we actually learned something new

`data_as_of_iso` advances only when the current tick provides source-backed facts. An empty-facts tick inherits the previous `data_as_of_iso`. `stale_after_iso` is computed from `data_as_of_iso`, not `last_updated_iso`, so the staleness banner fires based on data age, not write age.

**Tests that catch it:**
- `test_empty_facts_do_not_advance_data_as_of`: empty tick preserves data age
- `test_all_null_facts_treated_as_no_data`: all-null facts don't fake currency
- `test_stale_after_is_data_as_of_plus_maxage`: banner keys off data, not write

## Additional controls

### Date sanity (P1-1, targets F11)

A hallucinated or mis-parsed resolution timestamp (e.g., "2099-01-01") can never flip the incident to resolved. Future-dated and malformed timestamps are nulled before they reach the snapshot.

- `test_future_resolved_iso_suppressed`
- `test_malformed_resolved_iso_suppressed`
- `test_valid_resolved_iso_honored` (no over-suppression)

### Severity derivation (targets F3, F5)

Severity is **computed, not extracted** from the model. The writer derives it from structured fields (`residents`, `lifted`, `resolved_iso`, `injuries`). A partial-facts tick that only updates `videos` does not recompute severity. It carries the previous value forward. A blank or zero evacuee count still lowers it to "low."

- `test_partial_facts_dont_downgrade_severity`

### Gatherer failure contract (targets F6, F9)

If the gatherer fails (no API key, network error, model refusal), it exits non-zero and prints nothing to stdout. The writer step is skipped entirely. `status.json` is not touched. The staleness banner fires on schedule. The pipeline fails visibly stale, never confidently wrong.

- `test_graceful_failure_no_api_key`: exit non-zero, empty stdout

### UTF-8 integrity (targets encoding drift)

On Windows, `sys.stdin.read()` uses the locale's encoding (cp1252), which corrupts em-dashes and degree signs. The gatherer explicitly decodes `sys.stdin.buffer` as UTF-8. A client-side `fixMojibake` function acts as a backstop.

- `test_em_dash_survives_non_utf8_locale`
- `test_degree_sign_survives_non_utf8_locale`

## The principle: asymmetric gating

The central design principle is **asymmetric trust**:

| Direction | Gate | Rationale |
|-----------|------|-----------|
| Danger-side update (injuries, expansion, new statement) | Relays on 1 source | Over-warning is acceptable |
| Downgrade toward all-clear (lifted, resolved) | Requires ≥2 listed sources, ≥1 official | Under-warning is catastrophic |
| Data freshness | Does not advance on an empty answer | Stale-but-fresh is worse than visibly stale |
| Provenance | Dropped unless its website is on the AI's source list | A fabricated source is worse than a missing one |

This mirrors Anthropic's own approach to AI control: the system's authority is bounded by design, not by instruction. The corroboration gate doesn't ask the model to be careful. It holds back an all-clear unless two sources, one official, are listed.

## Test coverage summary

| Control | Tests | What they verify |
|---------|-------|-----------------|
| P0-1 Corroboration | 2 | Single-source downgrade suppressed; multi-source honored |
| P0-2 Provenance | 3 | Statements from unlisted websites dropped; unsourced statements rejected; URL well-formedness |
| P0-3 Freshness | 3 | Empty facts don't advance data age; staleness keys off data, not write |
| P1-1 Date sanity | 3 | Future/malformed dates nulled; valid dates honored |
| Severity derivation | 1 | Partial facts don't recompute severity |
| Gatherer failure | 1 | Non-zero exit + empty stdout on failure |
| Encoding | 2 | UTF-8 survives cp1252 locale |
| **Total control tests** | **15** | |

The rest of the suite covers schema validation, writer state-machine behavior (5-state sequence), safety-checker math (haversine, polygon), UI rendering contracts, encoding integrity, deployment-asset verification, and frozen-archive invariants.

## Why this matters

This is not an academic exercise. During the Garden Grove tank emergency, ~50,000 real people were evacuated. A dashboard using an LLM to summarize news has a specific failure mode that matters: the model confidently saying "it's safe" when it isn't.

The architecture was built so that a hallucinated all-clear is held back, and so that the dashboard fails toward going stale or showing fewer statements than it should. It does not fully get there. A December 2026 re-test showed that a false all-clear that lists two sources, one of them official, gets through, because the gate counts the sources and does not read them (see the correction in [failure-analysis.md](failure-analysis.md)).

The safety constraints were meant to make the page more trustworthy without making it less useful.
