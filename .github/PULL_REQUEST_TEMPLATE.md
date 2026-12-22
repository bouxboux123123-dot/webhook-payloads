## Provider & Event
- **Provider:** (e.g., Stripe, GitHub, Linear)
- **Event:** (e.g., `invoice.paid`)

## Checklist
- [ ] File placed at `payloads/<provider>/<event_name>.json`
- [ ] Valid JSON (2-space indented)
- [ ] All secrets, tokens, emails, and PII have been sanitized
