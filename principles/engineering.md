## Engineering decisions

- Start with the smallest change that satisfies the current requirement. Prefer the standard library and justify new dependencies.
- Extract shared logic when it represents one rule that must change consistently. Similar syntax alone is weak evidence.
- Split modules when they have distinct reasons to change. Use responsibility and testability to guide the split, without arbitrary line limits.
- When porting, identify the original behavior, constraints and compatibility requirements. Reimplement in the target language's idioms and verify against representative inputs.
