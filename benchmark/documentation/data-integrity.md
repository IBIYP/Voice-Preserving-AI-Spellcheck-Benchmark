# Data Integrity Notes

This benchmark is run in good faith. We test the free tiers of real tools, often
through web checkers that have no API, and we publish what we measured even when
a detail could not be recorded. This page explains the limits behind the numbers
on the main results page: which values are measured, which are projections, and
which runs are not directly comparable. None of it changes a measured score. It
is here so the results page can stay short without hiding anything.

## Measured, projected, and carried-forward values

The weekly trend charts mark every projected value with a hollow `P` and a
separate dotted segment. Projections are estimates, not measurements, and are
excluded from batch and core averages; other dotted lines in the charts mark
batch or core averages.

- **JSpell:** the measured v4 web-checker score (56.9%) is carried back to the
  missing v1 and v2 slots under a constant-quality assumption: that JSpell's
  quality did not change between those weeks. The v3 (52.3%) and v4 (56.9%)
  values remain measured results.
- **Sapling:** no measured score exists for the fresh repeat batches. Its
  measured v0.4 fixed-anchor score (94.6% quality composite) is carried across
  v1 to v4 under a constant-quality assumption, and the Dec 20 same-input
  retest (96.1%) stays as a measured result. The fixed anchor is a different
  10-passage set from the repeat batches, so this is a rough proxy, not a
  score on those batches.

Reference-only carry-forwards work the same way. When a provider was not
retested for a week, its latest saved score may appear as a fixed-anchor proxy.
A proxy is not a score on that week's fresh passages.

An older archived v0.3 progress chart showed Sapling at an estimated below-60%
v0.3 upper bound. That was an illustrative estimate under the retired v0.3
four-pillar rubric, not a measured result, and it is not used here. The
measured Sapling values in the repository are 93.8% (v0.3 H-suite, legacy
meta-score), 93.5% (v0.3 Blind-suite, legacy meta-score), 94.6% (v0.4 fixed
anchor), and 96.1% (Dec 20 same-input retest). The v0.3 values use a different
metric and are not comparable with the v0.4 composite.

## Same-input retest (2026-12-20 UTC)

The v4 passages were submitted again on 2026-12-20 UTC to check the current
BCorrect API on identical inputs. This is a same-input retest, separate from the
fresh-batch trend, and the API did not report a product version.

- **BCorrect:** 67.3% on retest versus 59.7% on the original v4 run, 7.6
  percentage points higher. This is a new observation, not evidence that an
  engine update caused the change; the API version was unreported.
- **JSpell free web checker:** 56.9%, a repeat of its earlier v4 score. It was
  run manually on all ten passages under the same one-shot suggestion policy
  (first suggested replacement per flagged word). This is a repeat measurement
  on one batch, not a guarantee of stable performance on other passages. The
  JSpell Cloud API is a separate route and remains blocked.
- **Sapling free web checker:** 96.1% (91.5% spelling, 100.0% grammar, 99.4%
  voice). The output was submitted manually, the site locale was not
  independently confirmed, and no product version was reported.
- **LanguageTool free web checker:** 46.0% (53.2% spelling, 0.0% grammar, 90.7%
  voice). This was a manual web run, separate from the LanguageTool API route
  used for repeat-v4. The selected locale was not independently confirmed, and
  the output includes the UK spelling "mould". It should not be read as a
  direct retest of the v4 API score.
- **DeepL Write:** 77.1% (85.1% spelling, 66.7% grammar, 76.0% voice). The
  submitted output used UK English forms, and the exact locale selection and
  product version were not reported. The free web checker was used in chunks
  because of its 200-character input limit, and the returned text was
  reassembled by passage before scoring. All ten full passage outputs are
  present in the saved file, but the chunk boundaries and individual chunk
  responses were not recorded. DeepL therefore did not process each whole
  passage in one context, so this is an exploratory same-input retest and is
  less directly comparable to tools that processed a full passage at once.
  Earlier DeepL batches do not record whether they were chunked, so their input
  handling cannot be confirmed as equivalent.

## Rough trend estimate (Nov 16 to Dec 20)

The all-tools chart connects endpoint assumptions with dotted lines to give a
rough view of how the tools may have changed. Only the solid circles are
measured repeat or retest scores; hollow squares are fixed-anchor proxies. It is
a visual estimate, not a measured week-by-week history, and its projected values
are excluded from measured batch and average calculations.

- BCorrect, TextGears, and DeepL use their measured v1 and Dec 20 retest scores.
- JSpell carries its v4 web score back to Nov 16 under a constant-quality
  assumption.
- LanguageTool carries its v2 web score back to Nov 16 and its v4 API score
  forward to Dec 20 after the API timed out. The Dec 20 manual web-checker
  result is reported separately in the same-input table because it is a
  different route. The LanguageTool route changed from web to API between those
  observations.
- Sapling uses its Nov 14 fixed-anchor score as a Nov 16 proxy and its Dec 20
  retest.
- Grammarly carries its Nov 14 fixed-anchor score flat to Dec 20 because it was
  not retested.

## Batch log notes

Each fresh batch uses ten brand-new passages (47-49 spelling plus 9-12 grammar
targets; 56-61 correction sites), so cross-batch moves are descriptive
snapshots, not a controlled week-to-week test.

- TextGears used its `/spelling` endpoint on v1 and switched to `/correct`
  (spelling plus grammar) starting on v2.
- DeepL Write's v2 and v3 web runs defaulted to UK English ("harbour", "crowd
  were"; "organised", "smoulder"), and its v4 web run also returned UK English
  ("colour", "carburettors", "tyres", "mould").
- LanguageTool web auto-detected Canadian English (en-CA) on the v3 passages.
  The v4 run used the free public LanguageTool API (6.9-SNAPSHOT, en-US,
  one-shot first suggestion).
- JSpell's free web checker is spelling-only and was run under a one-shot
  policy on v3 and v4. Its Cloud API remains blocked (HTTP 403).

## How to read the charts

- Filled marker (shape and colour identify the engine): a measured repeat or
  retest score.
- Hollow marker in the left panel: an anchor-only tool that was not retested.
- Hollow square: a fixed-anchor proxy in the all-tools rough estimate chart.
- Hollow `P`: an explicit projection from a stated measured value, joined by a
  dotted segment.
- Dotted line: a projection segment, a batch average, core average, or stated
  endpoint estimate, depending on the chart; the caption says which.
- Blank space: no measurement and no projection. We leave gaps rather than
  invent a value.

## Related records

- [Progress-tracking policy](progress-tracking.md)
- [Raw-results provenance](../raw_results/README.md)
- [Collection and publication policy](submission-policy.md)
- [Weekly history data](../raw_results/h_suite_weekly_history.json)
- [v4 retest runs](../raw_results/h_suite_repeat_v4_retest_2026-12-19_runs.json)
  and [scores](../raw_results/h_suite_repeat_v4_retest_2026-12-19_scores.json)
