# Raw Results

The v0.5 protocol is not frozen. This directory contains no v0.5 engine
outputs or scorecards, and no new provider calls have been made for it.

See the [protocol and freeze requirements](../documentation/benchmark-v0.5-draft.md)
before collecting anything. Do not copy outputs from another test method into
a v0.5 cache.

## Future cache contract

The future `v0.5_anchor_runs.json` cache must have:

- `metadata.status`: `"complete"`;
- `protocol_version` and `protocol_sha256`, matching the frozen manifest;
- `locale_mode`: `"automatic"`;
- `control_set_frozen_at_utc` and `collection_started_at_utc`, both timezone-
  aware UTC timestamps, with collection strictly after freeze;
- `engine_metadata`, keyed by engine, with `product_version`, `collection_route`,
  `source_url`, and `locale_setting` (`"auto-detect"` or `"not-set"`);
- `outputs`, keyed by all 20 sample IDs (`V05-01-en-US` through `V05-10-en-GB`),
  each with the exact input's SHA-256 and one non-empty output per engine;
- optional `latency_ms`, recorded only when actually measured (otherwise
  `null`).

Every engine in a run must have output for every sample. Missing, extra, or
changed inputs are errors; the scorer does not fill gaps or substitute another
locale. Preserve the exact submitted text and output where publication is
permitted. Record unreported version or route information explicitly rather
than estimating it.

## Privacy and external data

Do not include credentials, private customer text, or other sensitive material
in public result files. Submit only inputs and outputs that may be published.
The former spelling-pair panel has not been cleared for redistribution and is
not part of the v0.5 four-pillar score; see
[`../documentation/research-and-tooling-provenance.md`](../documentation/research-and-tooling-provenance.md).

## Separate weekly v0.4 H-suite repeat

The fresh weekly repeat is a separate series from the draft v0.5 anchor and the
original public v0.4 scorecard. Each repeat batch uses ten newly composed
passages and the v0.4 scoring weights. Compare providers within one batch;
because passages differ by week, cross-week score changes are descriptive and
not controlled evidence of provider improvement.

- [`h_suite_repeat_v1_runs.json`](h_suite_repeat_v1_runs.json) stores exact
  submitted inputs, provider outputs, and collection provenance.
- [`h_suite_repeat_v1_scores.json`](h_suite_repeat_v1_scores.json) stores the
  passage breakdown and provider scores. The current record is partial because
  the JSpell Cloud API control was blocked; DeepL Write was collected from its
  web demo and its latency was not measured.
- [`h_suite_weekly_history.json`](h_suite_weekly_history.json) is the
  week-indexed summary across repeat batches. It must not be merged into the
  v0.4 public anchor leaderboard or the v0.5 draft results.
- The weekly trend charts add clearly marked projections with hollow `P`
  markers: JSpell Free Web Checker for the missing `v1` and `v2` slots (using
  its measured `v4` values) and Sapling Grammar Checker for the missing `v1`
  to `v4` slots (using its measured v0.4 fixed-anchor score). Both are
  constant-quality estimates. These projected points are not added to the
  history JSON or to measured batch averages.
- Providers not retested for a week may appear separately as reference-only
  carry-forwards from the latest saved v0.4 score. They are not scores on that
  week's fresh passages.

See the [weekly comparison policy](../documentation/progress-tracking.md) and
[JSpell RapidAPI setup notes](../Docs/providers/JSPELL_RAPIDAPI_SETUP.md).

## Same-input v4 retest

The Dec 20, 2026 retest reuses the frozen `h-suite-repeat-v4` passages to
compare current BCorrect API, TextGears API, and DeepL Write outputs with their
earlier outputs on identical inputs. JSpell's and LanguageTool's free web
checkers and Sapling's free checker were also collected manually for all ten
passages. LanguageTool's web route is separate from the v4 API route. The
DeepL retest was collected in sub-200-character chunks and reassembled by
passage; chunk boundaries and individual chunk responses were not retained.
Earlier DeepL batches do not record whether they were chunked. The JSpell
Cloud API control is separate and remains blocked. Sapling and LanguageTool
locales were not independently confirmed. These results form a same-input
retest table in the root README; they are not a new weekly batch.

- [`h_suite_repeat_v4_retest_2026-12-19_runs.json`](h_suite_repeat_v4_retest_2026-12-19_runs.json)
  stores the submitted inputs, exact provider outputs, and collection details.
- [`h_suite_repeat_v4_retest_2026-12-19_scores.json`](h_suite_repeat_v4_retest_2026-12-19_scores.json)
  stores the rescored passage breakdown and provider summary.

For how these records are presented on the results page, see the
[data integrity notes](../documentation/data-integrity.md).
