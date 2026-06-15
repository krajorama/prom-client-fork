# OpenMetrics 2.0 Support — Design Plan

## Goals

Add support for the OpenMetrics 2.0 text format while keeping the existing
Prometheus text format and OpenMetrics 1.0 paths working unchanged.

Spec reference: <https://prometheus.io/docs/specs/om/open_metrics_spec_2_0/>

## What OM 2.0 changes (the bits we have to handle)

- **New content type**: `application/openmetrics-text; version=2.0.0; charset=utf-8`.
- **One composite line per series** for histograms and summaries, replacing the
  multi-line `_bucket` / `_sum` / `_count` and `_quantile` / `_sum` / `_count`
  layouts. Example for a classic histogram:
  ```
  acme_http_request_seconds{path="/api/v1"} {count:2,sum:120,bucket:[0.5:1,1:2,+Inf:2]} <value-ts?> [email protected]
  ```
- **`_created` lines are removed**. The series start time moves inline as
  `st@<seconds>` on each main metric line.
- **Counters** become one line per series with optional `_total` suffix (now
  SHOULD, not MUST) and inline `st@`.
- Exemplar timestamps become mandatory (we already emit them).
- Native (exponential / sparse) histograms are added but optional — out of
  scope for this plan; tracked separately.
- UTF-8 metric/label names with quoting — out of scope; tracked separately.

## Non-goals (kept as separate follow-ups)

- Native histograms (require new metric configuration and storage).
- UTF-8 metric / label names and the quoting rules around them.
- Multiple exemplars per sample.
- HTTP `Accept`-header content negotiation in `pushgateway` / scrape endpoints.

## Design

### 1. New content type, side by side with the existing two

In [lib/registry.js](../lib/registry.js):

- Add `Registry.OPENMETRICS_2_CONTENT_TYPE = 'application/openmetrics-text; version=2.0.0; charset=utf-8'`.
- Accept the new value in the constructor's content-type validation and in
  `setContentType()`.
- Add a matching `OpenMetrics2ContentType` member in [index.d.ts](../index.d.ts)
  and union it into `RegistryContentType`.

The OM 1.0 string keeps working as-is. Nothing about Prometheus text format
changes.

### 2. Structured per-series view on each metric

Each metric type adds a method (working name: `getSeries()` — final name
bikeshed later) that returns a per-series, not per-row, shape:

| Metric    | Series shape                                                                                           |
| --------- | ------------------------------------------------------------------------------------------------------ |
| Counter   | `{ labels, value, startTimestamp, exemplar? }`                                                         |
| Histogram | `{ labels, count, sum, buckets: [{le, cum}, …, {le: '+Inf', cum}], startTimestamp, bucketExemplars? }` |
| Summary   | `{ labels, count, sum, quantiles: [{quantile, value}, …], startTimestamp }`                            |
| Gauge     | `{ labels, value }`                                                                                    |

Source data is the same `LabelMap` store entries we already keep. No changes to
`Counter.inc`, `Histogram.observe`, etc.

**Compatibility:** existing `.get()` / `.getForPromString()` retain their
current flat shapes verbatim. The OM 1.0 and Prometheus text paths keep
consuming them. The OM 2.0 renderer is the only consumer of `getSeries()`.
Converging OM 1.0 onto the new shape later is possible but out of scope.

### 3. OM 2.0 renderer in `registry.js`

In `getMetricsAsString` (or a small dispatcher above it):

```js
if (isOpenMetricsV2(this.contentType)) {
  return renderOpenMetricsV2(this, metric);
}
// existing OM 1.0 / Prometheus path unchanged
```

`renderOpenMetricsV2(registry, metric)`:

- Renders `# HELP` / `# TYPE` headers same as today.
- One line per series:
  - **Counter**: `<name>_total{labels} <value> [<value-ts>] [st@<seconds>] [exemplar]`
    — `_total` emission controlled by the `useTotalSuffix` registry option
    (default `true` for migration smoothness). Spec says SHOULD, so respecting
    the existing pattern by default is reasonable.
  - **Histogram**: `<name>{labels} {count:N,sum:S,bucket:[le1:c1,…,+Inf:cN]} [<value-ts>] [st@<seconds>]`.
    Native histogram fields slot in when added in the follow-up PR.
  - **Summary**: `<name>{labels} {count:N,sum:S,quantile:[q1:v1,…]} [<value-ts>] [st@<seconds>]`.
  - **Gauge**: unchanged shape — single value, no `st@`.
- `# EOF` terminator (same as OM 1.0).
- No `_created` lines under OM 2.0, regardless of `enableCreatedTimestamps`.

### 4. Flag semantics carry-over

- `enableCreatedTimestamps` is **OM 1.0-only**. Under OM 2.0 it is a no-op
  (start timestamps are emitted inline as `st@` whenever a series has one;
  that's spec-standard and free).
- Optional: log a one-time warning if `enableCreatedTimestamps=true` is
  observed under OM 2.0 to help users notice the obsolescence.

### 5. Tests

Mirror the OM 1.0 test surface in a new `describe('OpenMetrics 2.0', …)` block:

- Constructor accepts the new content type and the new `setContentType` value.
- Counter emits one line per series with inline `st@` when `startTimestamp` is
  present.
- Histogram emits one composite line per series — buckets cumulative,
  `+Inf` present, sum and count present, no `_bucket` / `_sum` / `_count` lines.
- Summary emits one composite line per series with `quantile` and `sum` /
  `count` fields, no separate `_sum` / `_count` lines.
- Gauge unaffected.
- OM 1.0 output for the same metrics is unchanged (snapshot diff regression
  check).
- `enableCreatedTimestamps` does **not** produce `_created` lines under OM 2.0.
- Default labels propagate to OM 2.0 lines.

### 6. Suggested rollout

| PR       | Scope                                                                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **A** ✅ | OM 1.0 `_created` exposition (already merged on `expose-created` branch).                                                                   |
| **B**    | Add per-metric `getSeries()` returning the structured view. Pure addition, no exposition change. Includes thorough unit tests of the shape. |
| **C**    | Add `OPENMETRICS_2_CONTENT_TYPE` + the OM 2.0 renderer. Wires PR B into the exposition path. New describe block in `registerTest.js`.       |
| **D+**   | Follow-ups: native histograms, UTF-8 names with quoting, HTTP `Accept` negotiation, multiple exemplars.                                     |

PR B is small and risk-free (a parallel API surface). PR C is the user-facing
change; once it merges, OM 2.0 is available behind the content-type switch.

## Open questions

- **`_total` suffix under OM 2.0**: emit by default (today's behavior) or drop
  by default (matches spec SHOULD relaxation)? Recommend an explicit
  `useTotalSuffix` registry option with default `true` for migration.
- **Naming**: `getSeries()` vs `getStructured()` vs `getForOpenMetricsV2()`.
  Prefer a name not tied to a specific version, since the structured view
  is generally useful (e.g. eventual OM 1.0 converge, JSON consumers).
- **Aggregation**: `metricAggregators.js` currently flattens via `metric.values`
  and drops timestamps. It will need updates for OM 2.0 series-level
  aggregation. Likely part of PR C or a sibling PR.
