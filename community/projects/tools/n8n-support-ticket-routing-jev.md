# AI Support Ticket Routing Workflow by Goobin Jung (n8n workflow: Jev picks department and priority for campus support emails, with manual review below 0.7 confidence)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Importable n8n workflow that polls a Gmail inbox for support tickets, asks Jev two Choice questions (department: IT, Housing, Maintenance or Other; priority: low, medium or high) and forwards each ticket to the matching test inbox. Anything outside the three departments, below 0.7 confidence, or with a missing answer gets a Manual Review label instead. The export ships with automatic execution disabled, example recipient addresses and no saved credentials.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/GoobinJung/AI-support-ticket-routing-workflow) |
| Maintainer | [Goobin Jung](https://github.com/GoobinJung). Independently curated. |
| Format | n8n workflow JSON (HTTP Request node) |
| Requirements | Self-hosted n8n, a Gmail OAuth2 credential, and a TypeSafe API key stored as an n8n Bearer credential. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`workflows/support-ticket-routing.json`](https://github.com/GoobinJung/AI-support-ticket-routing-workflow/blob/b4f9b9e4f732e959680014f10a29d9acfa76151e/workflows/support-ticket-routing.json) at the pinned commit. |

## When to use

- n8n users who want a small, readable example of model-based ticket routing with a manual-review fallback.
- Mismatch: a ticketing system; it only forwards and labels Gmail messages.

## How it works

The JEV HTTP Request node in `workflows/support-ticket-routing.json` posts the email snippet to `https://api.typesafe.ai/v1/systemone` with `jev-latest` and two Choice questions; a Switch node routes on the answers and confidence. Integration evidence: [`workflows/support-ticket-routing.json`](https://github.com/GoobinJung/AI-support-ticket-routing-workflow/blob/b4f9b9e4f732e959680014f10a29d9acfa76151e/workflows/support-ticket-routing.json).

## Get started

Import the workflow JSON into n8n, connect Gmail and the TypeSafe credential, replace the example addresses, and test while unpublished.

```sh
git clone https://github.com/GoobinJung/AI-support-ticket-routing-workflow
# n8n > Workflows > Import from file > workflows/support-ticket-routing.json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Workflow diagram and routing rules: [github.com/GoobinJung/AI-support-ticket-routing-workflow#readme](https://github.com/GoobinJung/AI-support-ticket-routing-workflow#readme)

## Limits and data handling

Email snippets are sent to TypeSafe. Demonstrated on test inboxes. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit b4f9b9e4f732](https://github.com/GoobinJung/AI-support-ticket-routing-workflow/tree/b4f9b9e4f732e959680014f10a29d9acfa76151e). Inspected the README, licence status (no licence file) and `workflows/support-ticket-routing.json` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
