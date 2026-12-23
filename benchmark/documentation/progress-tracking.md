# Tracking Benchmark Progress

The v0.5 protocol is still a draft, with no results collected under that
protocol. A separate v0.4 H-suite repeat series is now being tracked for fresh
10-passage batches; completed rounds (`h-suite-repeat-v1`,
`h-suite-repeat-v2`, `h-suite-repeat-v3`, and `h-suite-repeat-v4`) are logged in
[`../raw_results/h_suite_weekly_history.json`](../raw_results/h_suite_weekly_history.json)
and plotted by `generate_charts.py` as two-panel charts separating the
`2026-11-14` v0.4 H-suite fixed anchor (left) from fresh repeat batches
(right). The weekly trend also shows explicit hollow `P` projections: JSpell
Free Web Checker copied back from its measured v4 result for the missing v1 and
v2 slots, and Sapling Grammar Checker copied across v1-v4 from its measured
v0.4 fixed-anchor score. These are separate from measured points and excluded
from batch averages; the same-input v4 retest appears after the fresh batches
as a separate comparison point. The v0.4 pillar bar chart
(`assets/pillars_breakdown.svg`) also shows the snapshot date and 95% confidence
intervals (`n=49` Spelling, `n=12` Grammar, `n=10` Voice passages).

## Fixed anchor

The ten paired passages and their controls are intended to remain unchanged
after review and freeze. Each run uses both locale variants for every passage,
with automatic dialect detection and no forced locale. This fixed set provides
the basis for week-to-week comparisons of the same inputs.

Keep each run immutable and record its protocol digest, collection timestamp,
engine/provider version (or `not reported`), route, source URL, locale
configuration, and latency method. Preserve missing latency as JSON `null`;
never estimate it. A provider output collected before the protocol was frozen
cannot be scored under the v0.5 cache contract.

## Weekly challenge

Each weekly repeat uses ten new H-suite passages and the existing v0.4 scoring
weights. Compare providers tested on the same frozen weekly batch. Keep every
batch and output immutable, with its dataset digest and collection provenance.

Scores from different weekly batches are tracked as descriptive observations,
not as a controlled measure of provider improvement: the passages differ, so
their difficulty may differ. Use the fixed anchor for same-input longitudinal
comparisons. When available, the same-route JSpell API control can help
interpret batch-to-batch difficulty, but it does not make different passages
equivalent. Keep JSpell Cloud API results separate from the JSpell free web
checker.

## Reporting

Publish only complete, provenance-recorded runs. Keep spelling, grammar, voice,
and negative-control-preservation pillars visible alongside the equal-weight
composite. Report known negative-control hits separately from unclassified
changes. Neither category is a general hallucination measure.

If the engine cohort, scoring method, or anchor changes, document a separate
series rather than silently joining scores. Do not publish a chart before
there are valid results.

### Explicit rough projections

For an exploratory estimate, a missing value may be projected from a stated
measured value when the assumption is described in the chart and in the
results text. Mark projected values separately from measurements and exclude
them from measured batch and core-cohort averages. Replace a projection if a
valid measurement for that batch is later collected. On the weekly charts,
JSpell's missing v1/v2 web-checker values copy its measured v4 score, and
Sapling's missing v1-v4 values copy its measured v0.4 fixed-anchor score; both
use hollow `P` markers and are excluded from averages. A rough trend may connect
stated endpoint assumptions with straight dotted lines, provided the chart
labels the measured observations and projected endpoints separately and
describes each assumption in the results text. The current all-tool chart
uses this approach for Nov 16 to Dec 20. Its JSpell v1/v2 web-checker values
copy the measured v4 result under a constant-quality assumption; the
LanguageTool series uses its v2 web result as the Nov 16 proxy and its v4 API
result after a Dec 20 API timeout. A Dec 20 LanguageTool web-checker retest is
recorded separately because it uses a different route from the API series.
Sapling and Grammarly use Nov 14 fixed-anchor scores as Nov 16
proxies; Sapling has a Dec 20 retest and Grammarly is held flat because it was
not retested. These values are estimates, not tested scores, and do not enter
measured batch or core averages.
