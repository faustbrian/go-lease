# Performance

[Documentation map](index.md) · [Repository README](../README.md)
[Next: API reference](api.md)

`go test ./... -run '^$' -bench . -benchtime=100ms -timeout=20m` measures
acquisition/release and renewal latency and allocation baselines. CI does not
run the benchmarks. Run live backend benchmarks in the deployment region before
setting TTL and margins; local memory results are not network predictions.

Contention serializes per key by design. Shard unrelated work across distinct
keys, keep renewal well below backend capacity, and bound client pools. Valkey
uses one script round trip per operation. PostgreSQL uses one statement per
operation and keeps fence rows permanently.

Record environment, Go version, backend version, concurrency, latency
percentiles, and allocations when changing a budget. A faster acquisition does
not justify reducing the resource-side fencing requirement.
