# OpenSpanGuard by alebgl77 (OTLP gateway that adds Jev relevance and nonsense scores to finished AI generation spans)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An OpenTelemetry enrichment gateway: completed generation spans pass through, Jev scores them (relevance, confidence and a nonsense probability), recognised content is removed, and the enriched traces go on to your collector with coverage, timeout and quality metrics for Prometheus and Grafana. Ships a keyless demo and a Docker stack. Developer preview; English and French docs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/alebgl77/openspanguard) |
| Maintainer | [alebgl77](https://github.com/alebgl77). Independently curated. |
| Format | Node.js (TypeScript) OTLP/HTTP JSON gateway + Docker Compose stack |
| Requirements | Node.js 22.15+ or 24; Docker for the stack; a TypeSafe key plus `OSG_EVALUATOR=jev` and `OSG_ALLOW_REMOTE_CONTENT=true` for live scoring. |
| License | [Apache-2.0](https://github.com/alebgl77/openspanguard/blob/297f9c8e58016e0e6a397e0b3802ab19a12316c0/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/core/scorer.ts`](https://github.com/alebgl77/openspanguard/blob/297f9c8e58016e0e6a397e0b3802ab19a12316c0/src/core/scorer.ts) at the pinned commit. |

## When to use

- Adding quality signals to AI traces you already export, without changing the application.
- Mismatch: offline evaluation suites; it scores live spans on the export path and adds export latency.

## How it works

`src/core/scorer.ts` sends the captured input and output of each finished span to TypeSafe's `/v1/systemone` with Score and Noul questions under a versioned rubric; `src/core/engine.ts` bounds concurrency and replay, records coverage when content or evaluation is missing, and the gateway strips recognised content before forwarding. The only other evaluator modes are `disabled` and a synthetic `demo`. Integration evidence: [`src/core/scorer.ts`](https://github.com/alebgl77/openspanguard/blob/297f9c8e58016e0e6a397e0b3802ab19a12316c0/src/core/scorer.ts).

## Get started

Run the keyless demo, then the local stack, then enable live Jev scoring.

```sh
git clone https://github.com/alebgl77/openspanguard.git && cd openspanguard
npm ci && npm run build
npm run demo   # loopback, no key
export OSG_EVALUATOR=jev OSG_ALLOW_REMOTE_CONTENT=true OSG_JEV_API_KEY=<your-api-key>
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Project site: [alebgl77.github.io/openspanguard/](https://alebgl77.github.io/openspanguard/)
- Integration guide: [github.com/alebgl77/openspanguard/blob/297f9c8e58016e0e6a397e0b3802ab19a12316c0/docs/integration.md](https://github.com/alebgl77/openspanguard/blob/297f9c8e58016e0e6a397e0b3802ab19a12316c0/docs/integration.md)
- Offline case study: [github.com/alebgl77/openspanguard/blob/297f9c8e58016e0e6a397e0b3802ab19a12316c0/docs/evidence/2026-10-22-offline-http-json.md](https://github.com/alebgl77/openspanguard/blob/297f9c8e58016e0e6a397e0b3802ab19a12316c0/docs/evidence/2026-10-22-offline-http-json.md)

## Limits and data handling

Jev receives captured prompt and response content before redaction, so it is off unless you opt in to remote content. Demo mode produces synthetic signals. The README's benchmarks are synthetic loopback measurements, not live Jev accuracy.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 297f9c8e5801](https://github.com/alebgl77/openspanguard/tree/297f9c8e58016e0e6a397e0b3802ab19a12316c0). Inspected the README, LICENSE and `src/core/scorer.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
