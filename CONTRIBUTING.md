# Contributing to Webhook Payloads

Thanks for helping grow this collection!

## How to add a payload

1. **Choose the path:** `payloads/<provider>/<event_name>.json` (lowercase, e.g., `payloads/stripe/invoice.paid.json`).
2. **Sanitize the data:** Replace any real secrets, API keys, tokens, emails, IPs, or personal data with safe placeholders (e.g., `example@example.com`, `127.0.0.1`, `whsec_example`).
3. **Format the JSON:** Ensure the file is valid, pretty-printed JSON (2-space indentation).
4. **Open a PR:** Fill out the PR template and submit!

## Ideas for first contributions
- Add a missing event for an existing provider (GitHub, Stripe, Discord, Slack, Shopify)
- Add a new provider (e.g., Linear, Vercel, Twilio, Clerk, Paddle, GitLab)
