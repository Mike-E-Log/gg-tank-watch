# GG Tank Watch

[![CI](https://github.com/Mike-E-Log/gg-tank-watch/actions/workflows/eval.yml/badge.svg)](https://github.com/Mike-E-Log/gg-tank-watch/actions/workflows/eval.yml)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**During a real chemical emergency, an AI gathered the news and plain code decided which of its updates reached the page.**

In May 2026 a chemical tank overheated in Garden Grove, California, and about 50,000 people had to leave their homes. My partner kept seeing the same story under new headlines, so I made one page for the two of us: what officials said, the news, and a map. It was not sent out to the public during the incident. It is now a frozen archive of May 21 to 26, 2026.

> **Informational only. Not official emergency guidance.** The incident resolved **May 26, 2026**. For any current emergency, call **911** and see **[ggcity.org/emergency](https://ggcity.org/emergency)**.
>
> *Independent and not affiliated with, endorsed by, or operated by the City of Garden Grove, the Orange County Fire Authority, Cal OES, the EPA, or any government agency.*

<p align="center">
  <img src="docs/assets/how-it-works.svg" alt="An AI reads news and official pages, then fills in a fixed form. A checker made of plain code, with no AI, reads the form. What passes goes to the page. What fails is dropped or held back." width="840">
</p>

<p align="center">
  <a href="https://ggtankwatch.org"><img src="docs/assets/preview-desktop-map.png" alt="Desktop view of GG Tank Watch: the map of the former evacuation zone, shelters and the tank facility" width="600"></a>
  &nbsp;
  <a href="https://ggtankwatch.org"><img src="docs/assets/preview-phone-news.png" alt="Phone view of GG Tank Watch: the News tab, where each item is labeled official, article or video, dated, and linked to its source" width="176"></a>
</p>

## Who did what?

| Part | Who did it |
|---|---|
| What the page must and must never do, including the rule that an all-clear needed two listed sources, one official | Me |
| Removing the address checker: only the fire authority can say if a street is safe | Me |
| Removing all non-English text: no fluent reviewer could check it | Me |
| The code, tests and docs | AI coding agents (Claude), directed by me |
| Reading news and official pages, then filling in a fixed form | An AI model (Claude) with web search |
| The archive's summaries and timeline | Compiled with AI help, then checked by people |
| Deciding which of the AI's updates reached the page | Plain code: [`scripts/update_status.py`](scripts/update_status.py) |

## How did the checker decide?

The AI could not write to the page. It answered with a fixed form ([`scripts/gather_facts.py`](scripts/gather_facts.py)), each quote with its link. By plan, the data was updated every 20 to 30 minutes; the saved record has gaps of several hours. The AI's instructions said facts were to be cross-referenced against multiple sources; the checker could only count the sources it listed.

The all-clear had a higher bar because a wrong "safe to go home" cannot be taken back.

| If the AI said... | The checker... | Known gap |
|---|---|---|
| "The evacuation is lifted" | Held it back unless the AI listed at least two sources, one of them official | It counted the listed sources and did not read them; two pages of one site counted as two |
| A new danger | Let it through; only the all-clear had the higher bar | Not checked: a false alarm could reach the page |
| A quote with a link | Dropped it when its website was not on the AI's own source list for that run | The AI wrote that list; a made-up quote on a listed site got through |
| A future or garbled all-clear date | Blanked it | A date from before the incident got through |
| An evacuee count that fell by over half, with no lift | Kept the old number | A drop to 0, or a wrong number that looks right, like 48,000 for 50,000 |
| Nothing at all | Kept the old "data as of" time, so the page showed its real age | Old news sent again, or a "found nothing" answer with some boxes filled in, looked new |

The danger level was worked out in code from the facts on the form; the AI could not set it directly. A blank or zero evacuee count still lowered it. Details: [`docs/AI_CONTROL_ARCHITECTURE.md`](docs/AI_CONTROL_ARCHITECTURE.md).

## How was it tested?

Fact-checker tests hand the checker a fake fact and pass only if it says no: a lone source claiming an all-clear, a quote from an unlisted site, a future date. Think of a smoke alarm test: the smoke is fake, the alarm's reaction is real. GitHub runs the automated tests on every push to main and every pull request.

In December 2026 the checker was tested again with new fake facts, and some got through. Those gaps are listed on this page, and the failure list carries a dated correction.

The limit: this shows the checker refuses the fakes it is handed, not how often the real AI was wrong.

## What problems were found, and what guards them now?

| Problem | How it was found | What changed | What guards it now |
|---|---|---|---|
| An address tool gave each address its own safety verdict | My call, May 26 ([design log D-030](docs/archive/DESIGN_LOG.md)) | Removed that day | [`test_safety.py`](eval/test_safety.py) |
| Vietnamese safety text no fluent reviewer could check | My call, May 30 ([D-033](docs/archive/DESIGN_LOG.md)) | All non-English text removed; readers sent to officials' translations | [`test_language_access.py`](eval/test_language_access.py) |
| 1 of 92 news links was wrong by one word, yet its note said "verified" | AI-run audit, June 4 ([section 3](docs/archive/AUDIT_2026-06-04.md)) | Swapped for a working source | [`test_news_archive_provenance_links.py`](eval/test_news_archive_provenance_links.py) |
| The terms and accessibility pages described removed features | Same audit ([section 6](docs/archive/AUDIT_2026-06-04.md)) | Both corrected | [`test_static_page_accuracy.py`](eval/test_static_page_accuracy.py) |
| 2 more links had stopped working (one gone, one behind a login) | AI-run audit, July 21 ([record](docs/archive/AUDIT_2026-07-21_FABLE5.md)) | Kept as the record, with dated notes in the data file (not shown on the page) | Same link test, which now names both links |
| The test runner reported success when zero tests ran | Same audit (finding D5) | It now fails | [`test_runner_selftest.py`](eval/test_runner_selftest.py) |
| 3 timeline entries cited the wrong article | Two AI judges, August 10 ([judge record](eval/rubrics/data_quality_results.md)) | Dated correction notes beside the original text | No automated guard; checked once, August 10 |
| 5 of the 6 ways to fail rated fully guarded had gaps | Re-test with fake facts, December 2026 ([correction note](docs/failure-analysis.md)) | The failure list and this page were corrected | No guard; left open. The AI step is retired and the data is frozen |

## What are the known limits?

The AI step is retired and the data is frozen. The checker gaps are written down here, not patched.

- **The safety check counted sources. It did not read them.** Before the page could say "safe to go home", the AI had to list at least two sources, one of them from an official website such as the fire authority. The check looked at the web address of each source. It did not read what the source said. In a test in December 2026, a made-up form said "safe to go home" and listed a fire authority link and a news link. The same form held a fire authority quote that said the orders were still in place. The check passed it.
- **It is not known how often the AI was wrong.** The AI's original answers were not saved, so there is nothing to count.
- **Of 12 known ways to fail, the list rated 6 fully guarded, 4 partly and 2 not at all** ([`docs/failure-analysis.md`](docs/failure-analysis.md)). The December 2026 re-test found gaps in five of the six rated fully guarded.
- **Two ways to fail had no test and no alert.** If the timed job had stopped, only the page's own "data as of" time would have shown it. A failed publish would have shown only in GitHub's run log.
- **The timeline check was narrow:** 32 of 67 entries, two judges from one AI vendor. It measured whether an entry matched a short summary of its cited source, not whether the entry was true.
- **The link test does not open the links.** It compares each link with a saved list of dead links. If a web page stops working later, the test still passes. A check on July 21 found two links like that.

## What is in the archive?

The News tab holds 92 items across 42 outlets: 57 articles, 23 videos and 12 official statements, none dated after the May 26 all-clear. The live archive at [ggtankwatch.org](https://ggtankwatch.org) is kept out of search engines on purpose. The page only relays what officials and outlets published; the project's own reading of the law, not reviewed by a lawyer, is in [`docs/LEGAL.md`](docs/LEGAL.md).

## What does it look like on a phone?

The top of this page shows the News tab on a phone. These are the other screens: the map, the summary of what happened, and the map in dark mode.

<p align="center">
  <a href="https://ggtankwatch.org"><img src="docs/assets/preview-phones.png" alt="Phone views of GG Tank Watch: the map, the What happened summary, and the map in dark mode" width="660"></a>
</p>

## Run it yourself

```bash
git clone https://github.com/Mike-E-Log/gg-tank-watch
cd gg-tank-watch
python -m http.server 8000 -d public   # then open http://127.0.0.1:8000/dashboard.html
python eval/run_all.py --skip integration   # in a second terminal, same folder
```

Expected (all green; the run prints its own counts where the dashes are):

```
  behavioral      --/--  (100.0% pass)
  schema          --/--  (100.0% pass)
----------------------------------------------------------------
  TOTAL           --/--  (100.0% pass)
```

The page, the checker and the tests need only Python 3's standard library (CI uses 3.12); the retired AI step also needed the `anthropic` package. `--skip integration` leaves out opt-in tests that need the internet. The data pipeline is frozen.

## Repository layout

```
public/    the page (dashboard.html), its data, and data/news_archive.json
scripts/   gather_facts.py (the AI step) and update_status.py (the checker)
eval/      the automated tests and the timeline check results
docs/      failure list, checker design, legal notes; design log and audits in docs/archive/
data/      the incident timeline and archive notes
```

## License

MIT, see [`LICENSE`](LICENSE). The safety disclaimer is in [`NOTICE`](NOTICE).
