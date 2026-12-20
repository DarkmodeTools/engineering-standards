## C# and .NET

- Enable nullable reference types in new projects. Respect existing migration boundaries. Validate external input and resolve warnings at their source. Document any invariant that justifies the null-forgiving operator.
- Use asynchronous I/O throughout the call chain. Return `Task` or `Task<T>` for asynchronous work. Reserve `async void` for event handlers and avoid blocking on `.Result` or `.Wait()`.
- Pass the caller's `CancellationToken` to cancellable operations. Distinguish requested cancellation from failure and test what happens to partial work.
- Use constructor injection for required collaborators. Keep service lifetimes compatible. A singleton must never capture a scoped dependency.
- Dispose owned resources with `using` or `await using` as appropriate. Leave disposal of container-owned services to the container.
- Catch exceptions where recovery or translation is meaningful. Preserve the original stack with `throw;` when rethrowing. Test observable outcomes for invalid input and dependency failures.
- Follow the repository's SDK, analyzer and formatting configuration. Run `dotnet format --verify-no-changes`, `dotnet build` and `dotnet test` against the affected solution or projects. Include the relevant test projects and report any skipped targets.
