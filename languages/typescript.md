## TypeScript

- Enable strict TypeScript checks; avoid any and unsafe assertions.
- Prefer native JavaScript and Node.js APIs before dependencies.
- Use descriptive names and explicit types at public boundaries.
- Run npm run format, npm run format:check, npm run lint, npm run typecheck and npm test before committing.
- Commit the npm lockfile and use npm ci in CI once generated.
- Report any checks that could not be executed.
- Treat external data as `unknown` until validated at runtime. Type assertions alone cannot validate a payload.
- Use discriminated unions for mutually exclusive outcomes where helpful. Keep transport adapters separate from domain decisions.
- Test the documented external contract with sanitized fixtures, including malformed responses and failure paths.
