# GG Tank Watch

[![CI](https://github.com/Mike-E-Log/gg-tank-watch/actions/workflows/eval.yml/badge.svg)](https://github.com/Mike-E-Log/gg-tank-watch/actions/workflows/eval.yml)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**A personal project from a real chemical emergency. It was not official guidance, and it was not sent out to the public during the incident. An AI gathered the news. Fixed safety rules, with no AI running in them, checked each update before it reached the website ([ggtankwatch.org](https://ggtankwatch.org)).**

In May 2026 a chemical tank overheated in Garden Grove, California. About 50,000 people had to leave their homes. The same story kept showing up under new headlines. So I made one website with all of it: what officials said, the news, and a map.

<p align="center">
  <img src="docs/assets/how-it-works.svg" alt="Two groups. Group one, AI did this: step 1, an AI searched news and official pages; step 2, the AI filled in a fixed form. Group two, no AI here: step 3, a checker with fixed rules and no AI running read the form; step 4, what passed went to the website, and what failed was dropped or held back." width="840">
</p>

<p align="center">
  <a href="https://ggtankwatch.org"><img src="docs/assets/preview-desktop-map.png" alt="Desktop view of GG Tank Watch: the map of the former evacuation zone, shelters and the tank facility" width="600"></a>
  &nbsp;
  <a href="https://ggtankwatch.org"><img src="docs/assets/preview-phone-news.png" alt="Phone view of GG Tank Watch: the News tab, where each item is labeled official, article or video, dated, and linked to its source" width="176"></a>
</p>

> **Informational only. Not official emergency guidance.** The incident resolved **May 26, 2026**. For any current emergency, call **911** and see **[ggcity.org/emergency](https://ggcity.org/emergency)**.
>
> *Independent and not affiliated with, endorsed by, or operated by the City of Garden Grove, the Orange County Fire Authority, Cal OES, the EPA, or any government agency.*

## How did it work?

The main idea: two parts did the work. An AI gathered the facts. A checker with no AI in it decided what to show.

Why split the work? An AI can be wrong and still sound sure. Fixed rules work the same way every time. They can also be tested.

The picture at the top shows the same two groups and four steps.

### <img src="docs/assets/label-ai.svg" alt="AI" height="20" align="absmiddle"> AI did this

1. **The AI searched the news.** An AI model (Claude) searched the web for new facts. It chose its own searches.
2. **The AI filled in a form.** The AI could not change the website (ggtankwatch.org) itself. It could only fill in a fixed form with 13 boxes.

### <img src="docs/assets/label-no-ai.svg" alt="No AI" height="20" align="absmiddle"> No AI here

3. **The checker read the form.** The checker follows fixed if-then rules. It does not ask an AI model or an AI agent anything. It works like a calculator: it follows its steps and does not think.
4. **The website showed what passed.** The checker put the answers that passed on the website. Answers that failed did not get there.

One thing is easy to mix up: building and running. AI coding agents wrote the checker's code, and I directed them. That was the building. When the checker ran, no AI was involved.

Here are five of the boxes on the AI's form:

| Box | What the AI put in it |
|---|---|
| Headline | One sentence on what is happening now |
| People evacuated | A number |
| Evacuation lifted | True or false |
| Official quotes | Each quote, who said it, when, and a link |
| Sources | Every web page the AI says it read |

Two details:

- By plan, the data was updated every 20 to 30 minutes. The saved record has gaps of several hours.
- The AI's instructions said facts were to be cross-referenced against multiple sources. That means checked against more than one source.

The AI step is in [`scripts/gather_facts.py`](scripts/gather_facts.py). The checker is in [`scripts/update_status.py`](scripts/update_status.py).

## What rules did the checker follow?

<img src="docs/assets/label-no-ai.svg" alt="No AI" height="20" align="absmiddle"> No AI runs at this step. The checker had five fixed rules. It ran them in this order on every form.

| If the form... | Then the checker... |
|---|---|
| had a quote with no link, or with a link to a website that was not in the form's Sources box | removed the quote |
| gave an end date for the incident that was in the future, or that could not be read | removed the date |
| said the evacuation was lifted or the incident was over, but listed fewer than two sources, or no official source | changed the answer back to "not lifted" or "not over" |
| showed the number of evacuated people falling by more than half, without saying "lifted" | kept the old number |
| had nothing in any box | left the old "data as of" time on the website |

Two things to know about these rules:

- **Good news needed more proof than bad news.** A wrong "safe to go home" cannot be taken back. Bad news, like a new injury, went straight to the website.
- **"Official" meant six websites.** They belong to the fire authority, the sheriff, the city, the state emergency office, the U.S. Environmental Protection Agency and the regional air quality agency. The checker looked only at the web address of each source.

The checker also set the danger level. It worked the level out from the facts on the form. The AI had no box for it. And when a box was missing from the form, the old value stayed on the website. More detail: [`docs/AI_CONTROL_ARCHITECTURE.md`](docs/AI_CONTROL_ARCHITECTURE.md).

## What could the checker not catch?

<img src="docs/assets/label-no-ai.svg" alt="No AI" height="20" align="absmiddle"> The checker is the part with no AI. It is a small program with fixed rules. It checked the form that the AI filled in.

**The checker only read the form. It never opened a web page.**

So it caught a form that broke a rule. It missed a form that followed every rule and was still wrong. These could get through:

- **A made-up quote.** Its link only had to go to a website in the form's Sources box. The AI filled in that box itself.
- **A false "lifted".** The form only had to list two sources, one of them official. The checker counted the sources. It did not read them. Two web pages from one website counted as two sources.
- **A date from before the incident.** The checker removed only future dates and dates it could not read.
- **A wrong number that looks right,** like 48,000 for 50,000. A drop to 0 also got through, and it lowered the danger level.
- **A "found nothing" answer with some boxes filled in.** It looked new. It moved the "data as of" time, wiped the evacuee count and lowered the danger level.
- **A false alarm.** Bad news had no source rule.

One test shows the problem. In December 2026 a made-up form said "lifted". It listed one fire authority link and one news link. The same form held a fire authority quote that said the orders were still in place. The checker passed it.

**No person approved each update.** During the incident, the checker was the only gate. For a public emergency website, I would add that step.

Nobody knows how often the real AI was wrong. Its original answers were not saved, so there is nothing to count.

The AI step is now retired, which means switched off for good. The data is frozen. So these gaps are written down here, not fixed.

## Who did what?

I made the decisions. AI coding agents wrote the code, and I directed them.

| Part | Who did it |
|---|---|
| What the website must and must never do | Me |
| The rule that the AI could not publish on its own | Me |
| Removing the address tool. It told people if their street was safe. Only the fire authority can say that. | Me |
| Removing all non-English text. No fluent reviewer could check it. | Me |
| Writing the code, tests and documents | AI coding agents (Claude), directed by me |
| Reading the news and filling in the form | <img src="docs/assets/label-ai.svg" alt="AI" height="20" align="absmiddle"> An AI model (Claude) with web search |
| Deciding which answers reached the website | <img src="docs/assets/label-no-ai.svg" alt="No AI" height="20" align="absmiddle"> The checker: fixed rules, no AI running |
| The archive's summaries and timeline | Compiled with AI help, then checked by people |

## How was it tested?

The tests give the checker fake forms. No AI is used in these tests. A test passes only if the checker says no.

Think of a smoke alarm test. The smoke is fake. The alarm's reaction is real.

Some of the fakes: one lone source that says the evacuation is lifted, a quote from a website that is not in the Sources box, and a future date. GitHub runs the automated tests again each time a change is proposed or added.

In December 2026 new fake forms were tried, and some got through. Those are the gaps listed above. The failure list has a dated correction: [`docs/failure-analysis.md`](docs/failure-analysis.md).

The limit: the tests show that the checker stops the fakes it is given. They do not show how often the real AI was wrong.

## What problems were found?

Eight problems were found from May to December 2026. Two were my own calls. AI-run reviews, two AI judges and a re-test found the other six. Each problem has a dated record.

<details>
<summary><b>Show all eight problems</b></summary>

<br>

| Problem | How it was found | What changed | What guards it now |
|---|---|---|---|
| An address tool told people if their own address was safe. | My call, May 26 ([design log D-030](docs/archive/DESIGN_LOG.md)) | Removed that day. | [`test_safety.py`](eval/test_safety.py) |
| The website had Vietnamese safety text. No fluent reviewer could check it. | My call, May 30 ([D-033](docs/archive/DESIGN_LOG.md)) | All non-English text was removed. Readers are sent to officials' translations. | [`test_language_access.py`](eval/test_language_access.py) |
| One of the 92 news links was wrong by one word. Its note still said "verified". | AI-run review, June 4 ([section 3](docs/archive/AUDIT_2026-06-04.md)) | Swapped for a working source. | [`test_news_archive_provenance_links.py`](eval/test_news_archive_provenance_links.py) |
| The website's terms page and accessibility page described features that were gone. | Same review ([section 6](docs/archive/AUDIT_2026-06-04.md)) | Both were corrected. | [`test_static_page_accuracy.py`](eval/test_static_page_accuracy.py) |
| Two more links had stopped working. One was gone. One was behind a login. | AI-run review, July 21 ([record](docs/archive/AUDIT_2026-07-21_FABLE5.md)) | Kept as the record. Dated notes were added to the data file. The notes do not show on the website. | The same link test. It now names both links. |
| The test runner reported success when zero tests ran. | Same review (finding D5) | It now fails. | [`test_runner_selftest.py`](eval/test_runner_selftest.py) |
| Three timeline entries pointed to the wrong article. | Two AI judges, August 10 ([judge record](eval/rubrics/data_quality_results.md)) | Dated correction notes sit beside the original text. | No automated guard. Checked once, on August 10. |
| The failure list rated six ways to fail as fully guarded. Five of those six had gaps. | Re-test with fake forms, December 2026 ([correction note](docs/failure-analysis.md)) | The failure list and this GitHub page were corrected. | No guard. Left open, because the AI step is retired and the data is frozen. |

</details>

## What else is not covered?

There are four more known limits.

<details>
<summary><b>Show the four limits</b></summary>

<br>

- **The failure list was too generous.** It names 12 known ways to fail. It rated 6 as fully guarded, 4 as partly guarded and 2 as not guarded ([`docs/failure-analysis.md`](docs/failure-analysis.md)). The December 2026 re-test found gaps in five of the six rated fully guarded.
- **Two ways to fail had no test and no alert.** If the timed job had stopped, only the "data as of" time on the website would have shown it. A failed publish would have shown only in GitHub's run log.
- **The timeline check was narrow.** It covered 32 of 67 entries. It used two judges from one AI company. It checked whether an entry matched a short summary of its source. It did not check whether the entry was true.
- **The link test does not open the links.** It compares each link with a saved list of dead links. If a web page stops working later, the test still passes. A check on July 21 found two links like that.

</details>

## What is on the website now?

The website is a frozen record of the incident. Nothing on it updates.

The News tab holds 92 items across 42 outlets: 57 articles, 23 videos and 12 official statements. None is dated after May 26. That is the day officials lifted the evacuation orders.

Three more facts:

- The news list is a separate file. It did not go through the checker.
- The website is kept out of search engines on purpose.
- The website only passes on what officials and news outlets published. The project's own reading of the law is in [`docs/LEGAL.md`](docs/LEGAL.md). A lawyer did not review it.

## What does it look like on a phone?

The top of this GitHub page shows the News tab on a phone. Here are three more screens: the map, the summary of what happened, and the map in dark mode.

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

You should see this. Every line should say 100.0% pass. The run prints its own counts where the dashes are.

```
  behavioral      --/--  (100.0% pass)
  schema          --/--  (100.0% pass)
----------------------------------------------------------------
  TOTAL           --/--  (100.0% pass)
```

Notes:

- The website, the checker and the tests need only Python 3. They need no extra packages.
- GitHub's own run uses Python 3.12.
- `--skip integration` leaves out the tests that need the internet.
- The retired AI step also needed the `anthropic` package.

## Where is everything?

```
public/    the website (dashboard.html) and its data
scripts/   gather_facts.py (the AI step) and update_status.py (the checker)
eval/      the automated tests and the timeline check results
docs/      the failure list, the checker design, legal notes; older notes in docs/archive/
data/      the incident timeline and archive notes
```

## License

MIT, see [`LICENSE`](LICENSE). The safety disclaimer is in [`NOTICE`](NOTICE).
