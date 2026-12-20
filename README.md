# Voice-Preserving Spellcheck Benchmark

This is an independent, volunteer-run benchmark, not a corporate product or
official certification. We put it together to see how well spelling and grammar
tools fix real mistakes without flattening the writer's voice, slang, or tone.
Anyone can run the scripts locally, poke at the numbers, and check our work.

## Start here

- [How we score](#how-we-score)
- [Results over time & snapshot](#results)
- [Tools in this benchmark](tools-we-test.md)
- [Want to help? (Volunteer guide)](CONTRIBUTING.md)
- [Our intent](#our-intent)
- [Next version (v0.5 draft)](#next-version-v05-draft)
- [Documentation index](documentation/README.md)

## How we score

The results below use the v0.4 scoring:

| Pillar | Weight | What it measures |
| --- | ---: | --- |
| Spelling | 43.75% | Did the tool fix the marked spelling mistakes? |
| Grammar | 31.25% | Did the tool fix the marked grammar mistakes? |
| Voice | 25% | Did the tool keep the writer's own words, slang, and style? |
| Unapproved edits | Not scored | How often the tool changed a marked spot to something wrong (shown separately) |

## Results

Writing tools change all the time, and scores can swing noticeably from one set
of passages to the next. Because of that, we lead with **results over time**
rather than treating any single run as a permanent ranking.

![Quality composite over time](assets/hybrid_score_comparison.svg)

*`v0.4` H-suite fixed anchor (`2026-11-14`, left) separated from fresh repeat runs (`repeat-v1` to `repeat-v4`, right), followed by the same-input v4 retest. JSpell's missing v1/v2 web-checker values are shown as explicit projections; other unmeasured values remain blank.*

<details>
<summary>See per-pillar trends over time (Spelling, Grammar, Voice, Unapproved Edits)</summary>

![Pillar 1: Spelling accuracy over time](assets/h_suite_history_spelling.svg)

![Pillar 2: Grammar accuracy over time](assets/h_suite_history_grammar.svg)

![Pillar 3: Voice preservation over time](assets/h_suite_history_voice.svg)

![Unapproved edit rate over time (lower is better)](assets/correction_site_diagnostic.svg)

</details>

### Fresh repeat runs log (`raw_results/h_suite_weekly_history.json`)

| Batch | Date | BCorrect (FMM) | TextGears API | DeepL Write (web) | LanguageTool (API / web) | JSpell |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `h-suite-repeat-v1` | 2026-11-16 | 59.2% | 49.0% | 83.0% | n/a | Blocked (API 403) |
| `h-suite-repeat-v2` | 2026-11-19 | 75.0% | 71.6% | 77.5% | 61.2% (web) | Pending web run / API 403 |
| `h-suite-repeat-v3` | 2026-11-29 | 73.8% | 69.9% | 76.7% | 67.2% (web) | 52.3% (web) / API 403 |
| `h-suite-repeat-v4` | 2026-12-16 | 59.7% | 88.7% | 85.7% | 55.5% (API) | 56.9% (web) / API 403 |

*Notes: Each batch uses 10 brand-new passages (47-49 spelling + 9-12 grammar targets; 56-61 correction sites), so cross-batch moves are descriptive snapshots, not a controlled week-to-week test. TextGears used its `/spelling` endpoint on `v1` and switched to `/correct` (spelling + grammar) starting on `v2`; DeepL Write's `v2`/`v3` web runs defaulted to UK English (`harbour`, `crowd were`; `organised`, `smoulder`), and its `v4` web run also returned UK English (`colour`, `carburettors`, `tyres`, `mould`). LanguageTool web auto-detected Canadian English (`en-CA`) on the `v3` passages, and `v4` used the free public `LanguageTool API` (`6.9-SNAPSHOT`, `en-US`, one-shot first suggestion). JSpell's free web checker is spelling-only and was run under a one-shot policy (first suggested replacement per flagged word) on `v3` and `v4`; its Cloud API remains blocked (HTTP 403).*

#### Same-input retest (`h-suite-repeat-v4`)

The v4 passages were submitted again on 2026-12-20 UTC to check the current
BCorrect API on identical inputs. This is a same-input retest, separate from
the fresh-batch trend above. The API did not report a product version.

| Run | BCorrect | TextGears | DeepL Write | LanguageTool free web checker | JSpell free web checker | Sapling web checker |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Original v4 (2026-12-16) | 59.7% | 88.7% | 85.7% | not retested | 56.9% measured | not retested |
| Retest (2026-12-20 UTC) | **67.3%** | 88.7% | 77.1% | 46.0% measured | 56.9% measured | 96.1% measured |

The retest BCorrect score is 7.6 percentage points above the original v4
result on these passages. This is a new observation, not evidence that the
engine update caused the change; the API version was unreported. JSpell's free
web checker was manually run on all ten of the same passages under the same
one-shot suggestion policy. Its retest score was also 56.9%; this is a repeat
measurement on this one batch, not a guarantee of stable performance on other
passages. The JSpell Cloud API is a separate route and remains blocked. As a
separate descriptive projection, its v4 score of 56.9% is carried backward to
the missing v1 and v2 web-checker slots under the assumption that its quality
stayed constant. Those two values are projections, not measurements; the v3
(52.3%) and v4 (56.9%) values remain measured results.
The weekly trend charts show the two JSpell estimates with hollow `P` markers
and a separate dotted segment. Both use the measured v4 score as an explicit
constant-quality assumption and are excluded from batch and core averages.
Other dotted lines in the charts mark batch or core averages. Sapling's free web checker scored 96.1% on the
same ten passages (91.5% spelling, 100.0% grammar, 99.4% voice). The output was
submitted manually; the site locale was not independently confirmed, and no
product version was reported.
LanguageTool's free web checker scored 46.0% on these passages (53.2% spelling,
0.0% grammar, 90.7% voice). This was a manual web run, separate from the
LanguageTool API route used for repeat-v4; the selected locale was not
independently confirmed. The output includes the UK spelling “mould”. Its
result should not be read as a direct retest of the v4 API score.
DeepL Write scored 77.1% (85.1% spelling, 66.7% grammar, 76.0% voice); its
submitted output used UK English forms. The exact locale selection and product
version were not reported. The free web checker was used in chunks because of
its 200-character input limit; the returned text was reassembled by passage
before scoring. All ten full passage outputs are present in the saved file,
but the chunk boundaries and individual chunk responses were not recorded.
This means DeepL did not process each whole passage in one context, so its
result is an exploratory same-input retest and is less directly comparable to
tools that processed a full passage at once. Earlier DeepL batches do not
record whether they were chunked, so their input handling cannot be confirmed
as equivalent.

#### Exploratory estimate from Nov 16 to Dec 20

The chart below connects endpoint assumptions with dotted lines to give a
rough view of how the tools may have changed. Only the solid circles are
measured repeat or retest scores; hollow squares are fixed-anchor proxies.
This is a visual estimate, not a measured week-by-week history, and its
projected values are excluded from measured batch and average calculations.
BCorrect, TextGears, and DeepL use their measured v1 and Dec 20 retest scores.
JSpell carries its v4 web score back to Nov 16 under a constant-quality
assumption. The LanguageTool line carries its v2 web score back to Nov 16 and
its v4 API score forward to Dec 20 after the API timed out; the Dec 20 manual
web-checker result is reported separately in the same-input table because it
is a different route. Sapling
uses its Nov 14 fixed-anchor score as a Nov 16 proxy and its Dec 20 retest;
Grammarly carries its Nov 14 fixed-anchor score flat to Dec 20 because it was
not retested. The LanguageTool route changed from web to API between those
observations.

![Rough linear endpoint estimates for all tools from Nov 16 to Dec 20](assets/h_suite_all_tools_linear_estimate.svg)

![Quality composites for the original repeat-v4 run and same-input retest](assets/h_suite_v4_retest_quality.svg)

![Spelling, grammar, and voice scores from the same-input retest](assets/h_suite_v4_retest_pillars.svg)

![Unapproved edit rate at annotated correction sites in the same-input retest](assets/h_suite_v4_retest_unapproved.svg)

Raw retest outputs and scores: [`h_suite_repeat_v4_retest_2026-12-19_runs.json`](raw_results/h_suite_repeat_v4_retest_2026-12-19_runs.json) and [`h_suite_repeat_v4_retest_2026-12-19_scores.json`](raw_results/h_suite_repeat_v4_retest_2026-12-19_scores.json). The API collection began at `2026-12-20T03:30:46Z`; manual web captures followed in the same session.

**All engines are tested at their free tier only** - free API plans and free web demos, exactly as a regular user would get them. We do not test paid tiers (e.g. Grammarly Pro, DeepL Pro), and results say nothing about what those versions would score. Passage length is also capped by the shortest free-tier limit (BCorrect's free API), which is why batches stay at 10 short passages.

### v0.4 H-suite baseline (point-in-time snapshot only)

> **Snapshot notice:** The table and bar chart below are a **single point-in-time snapshot** of the fixed 10-passage v0.4 H-suite (not a permanent ranking: tools update frequently, and the 95% confidence whiskers show how much small sample sizes like `n=12` grammar targets can vary).

| Engine | Spelling | Grammar | Voice | Unapproved edits | Quality composite | Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Grammarly** | 93.9% | 100.0% | 96.8% | 3 / 61 (4.9%) | **96.5%** | n/a |
| **Sapling** | 93.9% | 100.0% | 89.1% | 2 / 61 (3.3%) | **94.6%** | n/a |
| **DeepL Write** | 87.8% | 66.7% | 67.1% | 10 / 61 (16.4%) | **76.0%** | n/a |
| **BCorrect (FMM)** | 87.8% | 100.0% | 96.8% | 3 / 61 (4.9%) | **93.9%** | ~681.5 ms |
| **TextGears** | 75.5% | 66.7% | 83.2% | 7 / 61 (11.5%) | **74.7%** | ~974.3 ms |
| **LanguageTool** | 75.5% | 50.0% | 84.1% | 16 / 61 (26.2%) | **69.7%** | ~652.8 ms |
| **JSpell** | 71.4% | 33.3% | 84.9% | 18 / 61 (29.5%) | **62.9%** | n/a |

![Pillars breakdown snapshot with 95% confidence intervals](assets/pillars_breakdown.svg)

### Run the benchmark

The benchmark runs offline with zero third-party dependencies and evaluates saved engine outputs:

```bash
# Score the H-suite outputs and display the scorecard
python benchmark_4pillars_hybrid.py

# Regenerate all SVG charts in assets/
python generate_charts.py
```

## Verification and tests

Run the unit test suite with Python 3:

```bash
# Run all unit tests:
python -m unittest discover -s tests -v

# Run the focused v0.5 protocol validation tests:
python -m unittest discover -s tests -p test_benchmark_v05.py -v
```

## Data and privacy

Do not submit private or sensitive text to external writing services. Keep
credentials and personal information out of the repository. The supplemental
spelling-pair file remains under source and reuse review and is not part of the
four-pillar score. The newly drafted v0.5 passage set is dedicated under
CC0-1.0, but its similarity and rights review must be completed before public
release.

## Our intent

This is a small, volunteer-built community project: it doesn't belong to or
serve any one company. We're just trying to measure how writing tools behave on
real, messy human prose. Writers, researchers, and tool makers are all welcome
to open issues, suggest better test passages, or call out where our scoring can
be fairer.

## Next version (v0.5 draft)

v0.5 is still a draft and has no results yet. It proposes four equal pillars
(25% each): spelling, grammar, voice, and negative-control preservation. See
the [v0.5 draft](documentation/benchmark-v0.5-draft.md).

## Legal notes, fair use, and opt-out

- **Open and honest testing:** This benchmark is run in good faith. We have no
  interest in making anyone look bad. We just want to measure how writing tools
  perform on real writing.
- **Fair-use commentary:** We mention product names only to identify the tools
  we test, which we believe is nominative fair use (15 U.S.C. Section
  1125(c)(3)) and fair-use commentary (17 U.S.C. Section 107). Naming a product
  does not mean its maker endorses or sponsors this benchmark.
- **No warranty:** The scripts and scores are provided "as is." Results come from
  a specific test setup and are not a judgment of a tool's overall quality.
  Anyone can run the scripts offline to check our work.
- **Provider opt-out:** If a company does not want their tool tested in future
  rounds, they can open a [Provider opt-out ticket](.github/ISSUE_TEMPLATE/benchmark-opt-out.yml)
  and we will leave them out of future benchmarks. We ask providers to stay so
  the community has transparent data, but we always honor opt-out requests.

For full details, read our
[Collection, Publication, and Legal Policy](documentation/submission-policy.md).

## Licence

The benchmark software and documentation are licensed under Apache-2.0; see
[LICENSE](LICENSE) and [NOTICE](NOTICE). The v0.5 passages and annotations are
separate dataset material dedicated under CC0-1.0; see
[benchmark_data/LICENSE.txt](benchmark_data/LICENSE.txt) and
[its scope notes](benchmark_data/README.md). These data terms do not cover
software, provider outputs, or third-party material.
