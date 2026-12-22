# Webhook Payloads

A community-maintained collection of real-world, sanitized webhook JSON payloads for local development, testing, and mocking.

## Why this exists
Official webhook documentation often hides full payload examples behind dashboards or spreads them across pages. This repo gives you copy-pasteable, realistic JSON payloads so you can test your webhook handlers locally in seconds.

## Structure

```text
payloads/
├── discord/
│   └── message_create.json
├── github/
│   └── push.json
├── shopify/
│   └── orders_create.json
├── slack/
│   └── app_mention.json
└── stripe/
    └── payment_intent.succeeded.json
```

## Contributing

Contributions are welcome! Adding a new payload takes ~2 minutes:
1. Fork this repo
2. Add a sanitized `.json` file under `payloads/<provider>/<event_name>.json`
3. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for the quick checklist.
