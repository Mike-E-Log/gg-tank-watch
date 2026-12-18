# GG Tank Watch — Project Instructions

## What this is

A frozen historical archive of a resolved May 2026 methyl-methacrylate chemical-tank emergency in Garden Grove, California. It was built during the incident, when about 50,000 people were evacuated. It is a pure information conduit that routes to officials and authors no directives of its own. It is now frozen — no longer updated.

The organizing principle: responsible and helpful are the same lane. The safety constraints were meant to make the page more trustworthy and more useful, not less. Known gaps in the checker are listed in `README.md` and `docs/failure-analysis.md`. These principles map to widely published responsible-AI guidance (including Anthropic's).

## Safety principles (BINDING — govern all decisions)

| Principle | How this project applies it | Evidence |
|-----------|----------------------------------|----------|
| **Honesty / transparency** | Persistent disclosure: "compiled with AI assistance, checked by people" | disclosure string, eval guards |
| **Avoiding harm** | Information conduit only — routes to officials, authors NO directives. The §552/§230 line is load-bearing | `scripts/update_status.py`, `docs/CODE_OF_CONDUCT.md` |
| **Human oversight** | A person reviews all AI summaries pre-publish. English-only; safety copy is never surfaced in a language we can't reliably verify (G1); LEP residents are routed to officials | `docs/LANGUAGE_ACCESS.md`, `eval/test_language_access.py` |
| **Scalable oversight** | An automated eval harness monitors behavioral properties incl. the G1 language gate, provenance (no fabricated sources), and the corroboration gate on danger downgrades | `eval/` harness, `test_provenance.py`, `test_language_access.py` |
| **Responsible deployment** | `noindex` kept permanently by choice — search discoverability is not a goal; attorney review judged unnecessary for a resolved-incident archive | `vercel.json`, `robots.txt` |
| **No safety tradeoff** | Safety constraints made the product better (more trustworthy, more useful), not worse | conduit > verdict design |

## Constraints

- **G1:** No non-English safety copy. English-only by design — never surface a translation (even a link framed as ours) without reliable human verification; route LEP residents to officials.
- **No directives:** never tell anyone to evacuate or take action. Route to officials.
- **No new deps without approval.**
- **`noindex` is permanent:** the builder's decision (2026-06-09) — do not remove it, and do not re-raise the attorney/launch threads.

## Technical

- **Stack:** single-file static dashboard (`dashboard.html`), Python stdlib data pipeline (`scripts/`), pytest-style eval harness (`eval/`), Vercel static hosting.
- **Eval:** `python eval/run_all.py --skip integration` — verify by exit code/scorecard. Do not use `--quiet` to verify (it suppresses `[FAIL]` lines).
- **Data:** the pipeline is frozen/retired; the archive is no longer updated.
- **Branch workflow:** branch → PR → merge. Never push `main` directly.
