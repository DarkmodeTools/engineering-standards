## Architecture and contracts

- Record important invariants near the owning code or in architecture documentation. Explain what must remain true, why it matters and how it is tested.
- Integrate through documented contracts. Private types, source layout and incidental log wording can aid investigation but must never become operational dependencies.
- If a contract lacks a necessary signal, propose a minimal public capability. For example, expose a stable health metric before making another service parse diagnostic prose.
- Separate I/O, decoding, domain decisions and reporting where their responsibilities differ. Keep each subsystem independently testable.
- If a requested change conflicts with an invariant, explain the conflict and options before bypassing the boundary.
