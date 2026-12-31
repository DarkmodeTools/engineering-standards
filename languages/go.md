## Go

- Keep packages cohesive. Define small interfaces at the point of use when callers need a behavioral contract. Prefer concrete types elsewhere.
- Return errors for expected failures. Add useful context and wrap with `%w` when callers should inspect the cause. Use `errors.Is` or `errors.As` instead of matching error strings.
- Pass `context.Context` first to operations that support cancellation. Propagate deadlines and call the cancel function for derived contexts when work ends.
- Give every goroutine an owner, an exit condition and a way to observe completion. Bound concurrency and ensure blocked sends or receives can finish during shutdown.
- Test failure paths, cancellation and shutdown. Use table-driven tests for related cases and synchronization primitives instead of timing sleeps.
- Respect the module path, toolchain, build tags and generated assets required by the project. Review changes to `go.mod` and `go.sum` for unintended upgrades.
- Format changed Go files with `gofmt -w`. Run `go vet ./...` and `go test ./...` in each affected module with the required tags. For concurrency changes, run `go test -race ./...` on a supported target and report any gaps.
