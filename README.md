# Voice-Preserving Spellcheck Benchmark

This is an independent, volunteer-run benchmark, not a corporate product or
official certification. We put it together to see how well spelling and grammar
tools fix real mistakes without flattening the writer's voice, slang, or tone.
Anyone can run the scripts locally, poke at the numbers, and check our work.
The code, data, tests, and long-form docs all live in [`benchmark/`](benchmark/).

## Start here

- [How we score](#how-we-score)
- [Results over time & snapshot](#results)
- [Data integrity notes](benchmark/documentation/data-integrity.md)
- [Tools in this benchmark](benchmark/tools-we-test.md)
- [Want to help? (Volunteer guide)](CONTRIBUTING.md)
- [Our intent](#our-intent)
- [Next version (v0.5 draft)](#next-version-v05-draft)
- [Documentation index](benchmark/documentation/README.md)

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

Click any chart to open it in the zoomable viewer (mouse wheel zooms, drag pans,
double-click fits).

[![Quality composite over time](assets/hybrid_score_comparison.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=hybrid_score_comparison.svg)

*`v0.4` H-suite fixed anchor (`2026-11-14`, left) next to the fresh repeat runs (`repeat-v1` to `repeat-v4`, right) and the same-input v4 retest. Solid markers are measured scores, hollow `P` markers are explicit projections, and blank space means we did not measure that slot.*

<details>
<summary>See per-pillar trends over time (Spelling, Grammar, Voice, Unapproved Edits)</summary>

[![Pillar 1: Spelling accuracy over time](assets/h_suite_history_spelling.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=h_suite_history_spelling.svg)

[![Pillar 2: Grammar accuracy over time](assets/h_suite_history_grammar.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=h_suite_history_grammar.svg)

[![Pillar 3: Voice preservation over time](assets/h_suite_history_voice.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=h_suite_history_voice.svg)

[![Unapproved edit rate over time (lower is better)](assets/correction_site_diagnostic.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=correction_site_diagnostic.svg)

</details>

### Fresh repeat runs

Each batch uses ten brand-new passages, so a move from one batch to the next is
a descriptive snapshot, not a controlled week-to-week test. Full batch record:
[`benchmark/raw_results/h_suite_weekly_history.json`](benchmark/raw_results/h_suite_weekly_history.json).

| Batch | Date | BCorrect (FMM) | TextGears API | DeepL Write (web) | LanguageTool (API / web) | JSpell |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `h-suite-repeat-v1` | 2026-11-16 | 59.2% | 49.0% | 83.0% | n/a | Blocked (API 403) |
| `h-suite-repeat-v2` | 2026-11-19 | 75.0% | 71.6% | 77.5% | 61.2% (web) | Pending web run / API 403 |
| `h-suite-repeat-v3` | 2026-11-30 | 73.8% | 69.9% | 76.7% | 67.2% (web) | 52.3% (web) / API 403 |
| `h-suite-repeat-v4` | 2026-12-16 | 59.7% | 88.7% | 85.7% | 55.5% (API) | 56.9% (web) / API 403 |

*Notes: TextGears used its `/spelling` endpoint on `v1` and `/correct` from `v2`.
DeepL Write returned UK English on several runs, LanguageTool web auto-detected
Canadian English on `v3`, and JSpell's free web checker is spelling-only while
its Cloud API remains blocked (HTTP 403). Routes, locales, and versions for
every run are in the [data integrity notes](benchmark/documentation/data-integrity.md).*

#### Same-input retest (`h-suite-repeat-v4`)

The v4 passages were submitted again on 2026-12-20 UTC to check the current
BCorrect API on identical inputs. This is a same-input retest, separate from
the fresh-batch trend above. The API did not report a product version.

| Run | BCorrect | TextGears | DeepL Write | LanguageTool free web checker | JSpell free web checker | Sapling web checker |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Original v4 (2026-12-16) | 59.7% | 88.7% | 85.7% | not run | 56.9% measured | not run |
| Retest (2026-12-20 UTC) | **67.3%** | 88.7% | 77.1% | 46.0% measured | 56.9% measured | 96.1% measured |

BCorrect came back at **67.3%**, 7.6 percentage points above its original v4
score on these passages. We treat that as a new observation, not proof that an
engine update caused it: the API did not report a version. The web-checker
numbers are manual runs on the same ten passages, and they are not all clean
like-for-like retests. LanguageTool used a different route from the v4 API run,
and DeepL had to be chunked because of its 200-character input limit, so it
never saw a whole passage in one context. Sapling and LanguageTool locales were
not independently confirmed.

The full caveats for every tool - route changes, unreported versions, UK
spellings, and the JSpell and Sapling projections - are in the
[data integrity notes](benchmark/documentation/data-integrity.md).

[![Quality composites for the original repeat-v4 run and same-input retest](assets/h_suite_v4_retest_quality.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=h_suite_v4_retest_quality.svg)

[![Spelling, grammar, and voice scores from the same-input retest](assets/h_suite_v4_retest_pillars.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=h_suite_v4_retest_pillars.svg)

[![Unapproved edit rate at annotated correction sites in the same-input retest](assets/h_suite_v4_retest_unapproved.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=h_suite_v4_retest_unapproved.svg)

Raw retest outputs and scores: [`h_suite_repeat_v4_retest_2026-12-19_runs.json`](benchmark/raw_results/h_suite_repeat_v4_retest_2026-12-19_runs.json) and [`h_suite_repeat_v4_retest_2026-12-19_scores.json`](benchmark/raw_results/h_suite_repeat_v4_retest_2026-12-19_scores.json). API collection began at `2026-12-20T03:30:46Z`; manual web captures followed in the same session.

### Rough trend estimate (Nov 16 to Dec 20)

The chart below connects stated endpoint assumptions with dotted lines to give
a rough view of how the tools may have changed. Only the solid circles are
measured scores; hollow squares are fixed-anchor proxies, and projected values
are excluded from batch and core averages. It is a visual estimate, not a
measured week-by-week history. Each assumption behind it is listed in the
[data integrity notes](benchmark/documentation/data-integrity.md).

[![Rough linear endpoint estimates for all tools from Nov 16 to Dec 20](assets/h_suite_all_tools_linear_estimate.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=h_suite_all_tools_linear_estimate.svg)

**All engines are tested at their free tier only** - free API plans and free web demos, exactly as a regular user would get them. We do not test paid tiers (e.g. Grammarly Pro, DeepL Pro), and results say nothing about what those versions would score. Passage length is also capped by the shortest free-tier limit (BCorrect's free API), which is why batches stay at 10 short passages.

### v0.4 H-suite baseline (point-in-time snapshot only)

> **Snapshot notice:** The table and bar chart below are a **single point-in-time snapshot** of the fixed 10-passage v0.4 H-suite (not a permanent ranking: tools update frequently, and the 95% confidence whiskers show how much small sample sizes like `n=12` grammar targets can vary).

| Engine | Spelling | Grammar | Voice | Unapproved edits | Quality composite | Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Grammarly** | 93.9% | 100.0% | 96.8% | 3 / 61 (4.9%) | **96.5%** | n/a |
| **Sapling** | 93.9% | 100.0% | 89.1% | 2 / 61 (3.3%) | **94.6%** | n/a |
| **BCorrect (FMM)** | 87.8% | 100.0% | 96.8% | 3 / 61 (4.9%) | **93.9%** | ~681.5 ms |
| **DeepL Write** | 87.8% | 66.7% | 67.1% | 10 / 61 (16.4%) | **76.0%** | n/a |
| **TextGears** | 75.5% | 66.7% | 83.2% | 7 / 61 (11.5%) | **74.7%** | ~974.3 ms |
| **LanguageTool** | 75.5% | 50.0% | 84.1% | 16 / 61 (26.2%) | **69.7%** | ~652.8 ms |
| **JSpell** | 71.4% | 33.3% | 84.9% | 18 / 61 (29.5%) | **62.9%** | n/a |

[![Pillars breakdown snapshot with 95% confidence intervals](assets/pillars_breakdown.svg)](https://ibiyp.github.io/Voice-Preserving-AI-Spellcheck-Benchmark/viewer.html?chart=pillars_breakdown.svg)

### Run the benchmark

The benchmark runs offline with zero third-party dependencies and evaluates saved engine outputs:

```bash
# Score the H-suite outputs and display the scorecard
python benchmark/benchmark_4pillars_hybrid.py

# Regenerate all SVG charts in assets/
python benchmark/generate_charts.py
```

## Verification and tests

Run the unit test suite from the repository root with Python 3:

```bash
# Run all unit tests:
python -m unittest discover -s benchmark/tests -t benchmark -v

# Run the focused v0.5 protocol validation tests:
python -m unittest discover -s benchmark/tests -t benchmark -p test_benchmark_v05.py -v
```

## Data and privacy

Do not submit private or sensitive text to external writing services. Keep
credentials and personal information out of the repository. The supplemental
spelling-pair file remains under source and reuse review and is not part of the
quality composite or the v0.5 protocol. The newly drafted v0.5 passage set is
dedicated under CC0-1.0, but its similarity and rights review must be completed
before public release.

## Our intent

This is a small, volunteer-built community project: it doesn't belong to or
serve any one company. We're just trying to measure how writing tools behave on
real, messy human prose. Writers, researchers, and tool makers are all welcome
to open issues, suggest better test passages, or call out where our scoring can
be fairer.

## Next version (v0.5 draft)

v0.5 is still a draft and has no results yet. It proposes four equal pillars
(25% each): spelling, grammar, voice, and negative-control preservation. See
the [v0.5 draft](benchmark/documentation/benchmark-v0.5-draft.md).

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
[Collection, Publication, and Legal Policy](benchmark/documentation/submission-policy.md).

## Licence

The benchmark software and documentation are licensed under Apache-2.0; see
[LICENSE](LICENSE) and [NOTICE](NOTICE). The v0.5 passages and annotations are
separate dataset material dedicated under CC0-1.0; see
[benchmark/benchmark_data/LICENSE.txt](benchmark/benchmark_data/LICENSE.txt) and
[its scope notes](benchmark/benchmark_data/README.md). These data terms do not cover
software, provider outputs, or third-party material.
