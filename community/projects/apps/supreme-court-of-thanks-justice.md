# The Supreme Court of Thanks-Justice by mconatser (Hacksgiving family court: an LLM lawyer agent argues a kid's cases before a court where Jev decides every branch)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Built by a dad and his 11-year-old for Hacksgiving 2026 on two Fly.io Sprites. The lawyer is an Ollama tool-calling agent that interviews the child, reads the family code he wrote, searches precedent, rehearses in mock trials and files cases. The courthouse is deliberately not an agent: a deterministic pipeline where Jev scores contempt, classifies the case, checks sufficiency and precedent relevance, and polls a three-justice panel; an LLM writes the opinion only after the outcome is decided.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mconatser/supreme-court-of-thanks-justice) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/mconatser/supreme-court-of-thanks-justice#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; self-hosting needs two Fly.io Sprites with TypeSafe, Ollama, Box and AgentMail connectors. A stub mode runs without accounts. Checked 2026-11-29. |
| Jev evidence | [`src/shared/jev.ts`](https://github.com/mconatser/supreme-court-of-thanks-justice/blob/95f4f579b9c413f5da884d8c6eae5d2aadfc9312/src/shared/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [mconatser](https://github.com/mconatser). Independently curated. |
| Format | TypeScript (Node.js) web app |
| Platform and availability | Web app on two Fly.io Sprites (lawyer and court pages), TypeScript. |
| Jev's role | Every courthouse branch is a calibrated Jev probability with fixed thresholds; answers are stored so a resumed hearing doesn't re-ask and change the verdict. |
| Requirements | Node.js; for live use two Fly.io Sprites with TypeSafe, Ollama, Box and AgentMail connectors. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Families and builders curious about separating an agent from a decision-model judge.
- Mismatch: anything legal; it is a family game.

## How it works

`src/shared/jev.ts` sends hearing state and typed questions to TypeSafe's `/v1/systemone` through the Sprites connector; a stub (`GATEWAY_MODE=stub`) serves noisy canned answers for tests. Integration evidence: [`src/shared/jev.ts`](https://github.com/mconatser/supreme-court-of-thanks-justice/blob/95f4f579b9c413f5da884d8c6eae5d2aadfc9312/src/shared/jev.ts).

## Get started

Run the whole court in stub mode locally, then attach connectors on Sprites.

```sh
git clone https://github.com/mconatser/supreme-court-of-thanks-justice && cd supreme-court-of-thanks-justice
npm install
npm test   # tests use the built-in stub gateway
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture and hearing steps: [github.com/mconatser/supreme-court-of-thanks-justice#readme](https://github.com/mconatser/supreme-court-of-thanks-justice#readme)

## Limits and data handling

Case text goes to TypeSafe and Ollama through connectors. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 95f4f579b9c4](https://github.com/mconatser/supreme-court-of-thanks-justice/tree/95f4f579b9c413f5da884d8c6eae5d2aadfc9312). Inspected the README and `src/shared/jev.ts` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
