## Security and diagnostics

- Treat external input as untrusted. Validate shape, size and permitted operations before allocating resources or changing state.
- Use least privilege and minimize data collection. Review the maintenance, security and licensing of new dependencies.
- Use sanitized fixtures and redact sensitive fields before logging or forwarding diagnostics. Keep credentials and personal data out of reports, test snapshots and handoffs.
- Preserve security controls on failure. Test rejected input and verify that error messages give actionable context without leaking sensitive values.
