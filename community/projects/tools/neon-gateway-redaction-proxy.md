# Neon AI Gateway redaction proxy

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

API-compatible proxy for Neon AI Gateway on Neon Functions whose redaction module asks Jev, through the gateway's Decisions endpoint, to label possible personal data and secrets in each request, then replaces or blocks them by rule.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails) |
| Maintainer | [rishi-raj-jain](https://github.com/rishi-raj-jain). Independently curated. |
| Format | TypeScript proxy on Neon Functions (MIT) |
| Requirements | Node.js 24+, a Neon account with AI Gateway prepaid credits, and the Neon CLI. |
| License | [MIT](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/policies/redaction/jev.ts](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/src/policies/redaction/jev.ts), [src/policies/redaction/candidates.ts](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/src/policies/redaction/candidates.ts) at the pinned commit. |

## When to use

- You route model traffic through Neon AI Gateway and want personal data and secrets redacted before requests reach it.
- You want an example of Jev labeling spans for a redaction policy.

## How it works

The proxy finds candidate spans, and src/policies/redaction/jev.ts sends candidates and guardrail questions to Jev on the gateway path /typesafe/v1/systemone; labeled values are replaced with placeholders or blocked, placeholders are restored in replies, and counts are logged. Integration evidence: [src/policies/redaction/jev.ts](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/src/policies/redaction/jev.ts), [src/policies/redaction/candidates.ts](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/src/policies/redaction/candidates.ts) at the pinned commit.

## Get started

```sh
git clone https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails
cd neon-ai-gateway-proxy-redaction-guardrails
npm install
neon link
neon deploy
```

See the README and Neon guide for schema setup and per-key rules. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/README.md)
- Jev integration: [src/policies/redaction/jev.ts](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/src/policies/redaction/jev.ts)
- Jev integration: [src/policies/redaction/candidates.ts](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/blob/f625f551717015ef3d0aa2d87fc0e6f3f614772d/src/policies/redaction/candidates.ts)

## Limits and data handling

Runs on Neon and uses prepaid AI Gateway credits, so it is tied to that platform and can incur charges. Request text is sent to Jev through the gateway for labeling.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit f625f5517170](https://github.com/rishi-raj-jain/neon-ai-gateway-proxy-redaction-guardrails/tree/f625f551717015ef3d0aa2d87fc0e6f3f614772d). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
