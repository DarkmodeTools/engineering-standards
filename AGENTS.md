# Agent instructions

## Engineering principles

- YAGNI: implement only requirements needed by the current milestone. No speculative features or extension points.
- KISS: prefer straightforward, readable solutions and small, focused changes.
- Prefer the language's standard library and native platform APIs before adding dependencies. Justify each new dependency.
- No obtuse abstractions: introduce an abstraction only when concrete use cases demonstrate its value. Prefer explicit control flow and descriptive names.
- Keep responsibilities narrow; test observable behavior and document important tradeoffs.

## Development workflow

- Work in small, independently reviewable slices.
- Run applicable formatters, linters and tests before committing.
- Report checks that could not be run; never claim unverified success.
- Keep documentation current; do not weaken acceptance checks to pass CI.

## Testing and quality assurance

- All new and modified code must be covered by meaningful automated tests appropriate to its behavior and risk. Testing is part of the definition of done.
- Write unit tests for isolated logic, including relevant edge cases and failure paths.
- Write integration tests where components, services, persistence or external interfaces interact.
- Add regression tests for bug fixes wherever applicable; demonstrate the original failure before the fix when practical.
- Use Playwright for end-to-end tests when browser-based user journeys require validation. Prioritize critical workflows over exhaustive UI coverage.
- Prefer deterministic tests of observable behavior over implementation details. Avoid unnecessary mocks, brittle tests and arbitrary coverage targets.
- Run relevant tests before committing and keep applicable CI test gates enabled. Explicitly report any tests that cannot be executed or justified exceptions; never claim unverified success.
