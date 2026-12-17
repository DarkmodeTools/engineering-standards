## Rust design and testing

- Use ownership and borrowing deliberately. Avoid unnecessary clones and prefer ownership transfer or message passing when coordinating tasks.
- Minimize shared mutable state. Avoid mutable globals and singletons. When using `Arc<Mutex<T>>`, explain the shared invariant and keep critical sections small.
- Model distinct states with enums and use types to prevent invalid combinations where practical. Test accepted and rejected transitions.
- Keep transport and I/O separate from parsing and domain logic. Test codecs with round trips, known fixtures and invalid input.
- Propagate recoverable errors with context. In production paths, use `unwrap()` or `expect()` only when a documented invariant guarantees success.
- Run applicable Clippy checks and tests before committing. Follow the repository's feature matrix and lockfile policy.

## Mandatory Rust formatting

Whenever Rust source code is created or modified, agents MUST run the following commands from the repository root before committing or pushing:

```sh
cargo fmt --all
cargo fmt --all -- --check
```

Always run the formatter itself, not just the check. Include all resulting formatting changes in the commit. Do not knowingly commit or push unformatted Rust code.

If the execution environment lacks a Rust toolchain or repository checkout, explicitly report that formatting could not be executed. Do not claim formatting passed. Use a formatting-capable environment before treating the changes as ready to merge.

Keep existing CI formatting checks enabled.

## Automated fallback

When local formatting is unavailable, use a draft PR on a `feat/` or `fix/` branch and let CI apply formatting. The repository requires a `FORMAT_BOT_TOKEN` secret with contents write access for the correction job. Never expose the token to source execution. Require Final Rust acceptance on the corrected revision before merging.

## Cargo lockfile maintenance

For repositories that commit a root Cargo.lock, resolve manifest changes with
`cargo metadata --format-version 1` and verify with
`cargo metadata --locked --format-version 1`. Preserve existing locked versions
where Cargo permits; do not run cargo update or regenerate the entire lockfile
merely to repair consistency. Review dependency changes.

The automated formatting fallback may also add or modify the root Cargo.lock.
It must not modify Cargo.toml, delete the lockfile, or accept other paths beyond
the existing source allowlist. Keep FORMAT_BOT_TOKEN, same-repository feat/fix
branch restrictions, non-force pushes, and fresh acceptance checks on the
corrected revision. Locked Clippy and tests remain mandatory.
