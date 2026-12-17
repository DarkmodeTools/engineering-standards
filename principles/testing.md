## Testing contracts and behavior

- Cover new and changed behavior with deterministic tests. Exercise isolated decisions with unit tests and interactions through integration tests.
- For a bug fix, reproduce the failure before the change when practical and retain a regression test.
- Test invariants across valid and rejected transitions. For codecs, combine round trips with independent fixtures, malformed inputs and boundary values. Matching encoder and decoder bugs can survive a round trip.
- Use Playwright for critical browser journeys when end-to-end validation is needed. Keep environment-dependent checks distinguishable from deterministic tests and report skips.
