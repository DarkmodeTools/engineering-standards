## Development workflow for agents

- Confirm the requested behavior, local instructions and affected contracts. Identify the smallest independently reviewable change.
- Preserve established architectural decisions. If progress requires breaking an invariant, describe the blocker, consequences and available options before proceeding with that change.
- Record unrelated defects separately. Expand scope only with authorization.
- Review the final diff, run applicable formatters, builds, linters and tests, and update affected documentation. Report assumptions, skipped checks and remaining risks.
