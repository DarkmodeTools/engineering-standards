# Engineering standards

[AGENTS.md](AGENTS.md) is the self-contained DarkmodeTools baseline. The guides below expand on those rules and provide language-specific additions.

## Adopt the standards

1. Copy the baseline into a new project's AGENTS.md. In an existing project, reconcile it with local rules and preserve stricter constraints.
2. Append the applicable [Rust](languages/rust.md), [TypeScript](languages/typescript.md), [Go](languages/go.md) or [C#](languages/csharp.md) instructions. In mixed projects, scope commands to the relevant packages. Match checks to the actual tooling and only describe automated fallbacks that are configured.
3. Add local invariants and verification commands. Commit the result in the consuming repository so agents can work offline. Review future updates through pull requests.

The Rust CI workflow remains a reference for `.github/workflows/ci.yml`.

## Principles

- [Engineering decisions](principles/engineering.md)
- [Architecture and contracts](principles/architecture.md)
- [Testing behavior](principles/testing.md)
- [Security and diagnostics](principles/security.md)

## Agent workflows

- [Development](agents/development.md)
- [Review](agents/review.md)
- [Handoff](agents/handoff.md)

When changing a shared rule, update the baseline and its relevant guide together. Keep project-specific exceptions in consuming repositories.

Licensed under 0BSD.
