# Veilgate by Rajdeep Ratan (PII and DLP redaction firewall for LLM pipelines: a regex fast path plus Jev decides allow, redact, reroute or block, reversibly)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

TypeScript library and proxy that sits between your app and a cloud LLM. A local regex fast path finds secrets and personal data, Jev evaluates the uncertain spans, and a policy decides per span whether to allow, redact, reroute to a local model or block; redactions become typed placeholders kept in an in-memory vault and are restored in the model's reply, so the protected model sees only placeholders. It runs in deterministic mock mode with no key by default and fails closed: a Jev error never becomes an allow. Packages cover the core, policies, HTTP proxy middleware (Express/Fastify), LangChain and Vercel AI SDK middleware.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rajdeepratan/veilgate) |
| Maintainer | [Rajdeep Ratan](https://github.com/rajdeepratan). Independently curated. |
| Format | TypeScript (strict ESM) pnpm monorepo; npm packages `veilgate`, `veilgate-policy`, `veilgate-proxy` |
| Requirements | Node.js 22+; a TypeSafe API key for live Jev evaluation (mock mode needs none). |
| License | [MIT](https://github.com/rajdeepratan/veilgate/blob/33d7c5145a38d99cf3234b2af99122e3237156b0/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`packages/core/src/jev/adapter.ts`](https://github.com/rajdeepratan/veilgate/blob/33d7c5145a38d99cf3234b2af99122e3237156b0/packages/core/src/jev/adapter.ts) at the pinned commit. |

## When to use

- Teams sending user data to hosted LLMs who need redaction with a model-based second check and exact restoration.
- Mismatch: compliance certification; it is a library you configure.

## How it works

`packages/core/src/jev/adapter.ts` wraps `@typesafe-ai/sdk` and calls `systemOne` on `https://api.typesafe.ai/v1/systemone` with typed questions about each candidate span; a mock adapter is the default. Integration evidence: [`packages/core/src/jev/adapter.ts`](https://github.com/rajdeepratan/veilgate/blob/33d7c5145a38d99cf3234b2af99122e3237156b0/packages/core/src/jev/adapter.ts).

## Get started

Install the core package and try it in mock mode, then add a key for live evaluation.

```sh
npm install veilgate
npm install veilgate-proxy   # optional: Express / Fastify / raw HTTP middleware
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Docs site: [rajdeepratan.com/veilgate](https://rajdeepratan.com/veilgate)

## Limits and data handling

In live mode, candidate spans and surrounding context are sent to TypeSafe for evaluation; the redaction vault is in memory.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 33d7c5145a38](https://github.com/rajdeepratan/veilgate/tree/33d7c5145a38d99cf3234b2af99122e3237156b0). Inspected the README, LICENSE and `packages/core/src/jev/adapter.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
