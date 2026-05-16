# kite-mcp-metrics

Telemetry primitives for the `algo2go/*` module family — Prometheus-exposition
counters, histograms, and daily-bucket gauges. Pure stdlib at runtime
(`stretchr/testify` is a test-only dependency).

## Surface

- **`metrics.Manager`** — the top-level container. Exposes counter +
  histogram + daily-gauge collection plus an HTTP handler that emits the
  Prometheus text format on `/metrics`.
- **`metrics.Histogram`** — fixed-bucket histogram (latency-shaped buckets
  in milliseconds; configurable via `WithBuckets`). Emits
  `<name>_bucket{le="..."}` series + `_count` + `_sum`.
- **Daily-bucket gauges** — per-day counters that roll over at midnight UTC,
  for tracking unique-users / login-count / per-day-tool-call shapes
  without time-series cardinality explosion.

## Origin

Extracted 2026-05-16 from `github.com/algo2go/kite-mcp-bootstrap/app/metrics`
as Phase 0 of the bootstrap-decomposition arc (see
`kite-mcp-bootstrap/.research/bootstrap-decomp-empirical-mapping.md`).
Zero behavior change at extraction; the only consumer (`kite-mcp-bootstrap`)
imports this module via `replace` during the Phase A canary window, then
via GOPROXY once Phase B canary deletion lands.

## License

MIT — see [LICENSE](LICENSE).
