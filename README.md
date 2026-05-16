# kite-mcp-metrics

[![Go Reference](https://pkg.go.dev/badge/github.com/algo2go/kite-mcp-metrics.svg)](https://pkg.go.dev/github.com/algo2go/kite-mcp-metrics)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Telemetry primitives for the `algo2go/kite-mcp-*` module family. Pure-stdlib
counters, daily-bucket gauges, and tool-latency histograms with Prometheus
text-format exposition. Zero external runtime dependencies; `stretchr/testify`
is a test-only dep.

## Status

**v0.1.0 — production.** Extracted 2026-05-16 from
`github.com/algo2go/kite-mcp-bootstrap/app/metrics` as Phase 0 of the
bootstrap-decomposition arc. Behavior-preserved across the extraction; the
canonical consumer (`kite-mcp-bootstrap`) and the orchestration root
(`kite-mcp-kc`) both depend on `v0.1.0` via GOPROXY.

## Install

```bash
go get github.com/algo2go/kite-mcp-metrics@v0.1.0
```

## Quick start

```go
import "github.com/algo2go/kite-mcp-metrics"

mgr := metrics.New(metrics.Config{
    Logger:                  myLogger,        // *slog.Logger; nil → slog.Default()
    DailyUserRetentionDays:  90,              // 0 → no auto-cleanup
})
defer mgr.Shutdown()

// Counters
mgr.Increment("tool.calls.get_holdings")
mgr.IncrementBy("tool.bytes_out", int64(len(body)))

// Daily-bucket gauges (per-UTC-day rollover; cardinality-safe alternative
// to a unique-user time series)
mgr.IncrementDaily("logins.total")
mgr.TrackDailyUser(email)                    // dedup-set; counts unique users

// Read back
todaysUsers := mgr.GetTodayUserCount()
all         := mgr.GetAllCounters()

// Serve Prometheus exposition at /metrics
http.HandleFunc("/metrics", mgr.HTTPHandler())
// Admin-gated variant (includes operational counters intended for operators)
http.HandleFunc("/admin/metrics", mgr.AdminHTTPHandler())
```

## Public API

- **`metrics.Manager`** — top-level container; thread-safe across all
  operations. Constructed via `New(Config)`.
- **Counters** — `Increment(key)`, `IncrementBy(key, n)`, `GetCounterValue(key)`,
  `GetAllCounters()`.
- **Daily-bucket gauges** — `IncrementDaily`, `IncrementDailyBy`,
  `TrackDailyUser`, `GetDailyUserCount(date)`, `GetTodayUserCount`.
  Daily rollover at midnight UTC; old buckets auto-cleaned per
  `Config.DailyUserRetentionDays`.
- **Tool histograms** — `ToolBucket`, `ToolHistogramSnapshot`,
  `HistogramSource` (a callback contract that lets the bootstrap layer
  feed live tool-latency snapshots into the Prometheus output without
  this module coupling to the tool registry).
- **HTTP exposition** — `WritePrometheus(buf)`, `HTTPHandler()`,
  `AdminHTTPHandler()`. Emits standard `<metric>` / `<metric>_count` /
  `<metric>_bucket{le="..."}` lines compatible with Prometheus 2.x
  scraping.
- **Lifecycle** — `CleanupOldData()` (callable manually), `Shutdown()`
  (stops the background daily-rollover goroutine).

## Used by

- `algo2go/kite-mcp-bootstrap` — composition-root wiring; mounts the
  `/metrics` HTTP handler on the public mux and feeds tool-latency
  snapshots in via the `HistogramSource` callback.
- `algo2go/kite-mcp-kc` — manager-side counters for session lifecycle,
  per-user activity, and audit-event throughput.

## Design

The Phase 0 extraction kept the module deliberately small and stdlib-only.
Cardinality safety is the load-bearing design choice: daily-bucket gauges
exist so callers can track "unique users today / yesterday / last 30 days"
without exploding the Prometheus label space the way a `user="<email>"`
label dimension would. The auto-cleanup goroutine bounds memory growth at
`Config.DailyUserRetentionDays` × peak-DAU-set-size.

The `HistogramSource` callback inverts the dependency: this module knows
about histogram SHAPE (buckets, count, sum) but never about WHICH tools
emit histograms — that knowledge lives in `kite-mcp-tools-common` and the
bootstrap's tool-registry. The callback is invoked at scrape time,
guaranteeing the exposed numbers are always fresh.

Related modules:
- `algo2go/kite-mcp-clockport` — `Clock` port (could replace
  `time.Now()` for deterministic daily-rollover tests if needed; not
  currently wired).
- `algo2go/kite-mcp-tools-common` — owns the tool-latency-instrumentation
  middleware that feeds `HistogramSource`.

## Contributing

Issues + PRs at [github.com/algo2go/kite-mcp-metrics](https://github.com/algo2go/kite-mcp-metrics).
MIT licensed.

## License

MIT — see [LICENSE](LICENSE).
