# FanOut by anaverse (audit which AI-search sub-questions your site answers, half-answers or misses, judged by Jev)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Takes a topic, the sub-questions an AI search engine fans it out into, and one site's pages, then checks every passage against every question and labels each question Answered, Mentioned but not answered, or Not covered. Includes a Next.js web app that replays an example audit without keys, a CLI and an optional second-opinion verifier.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anaverse/ai-search-fanout-audit) |
| Maintainer | [anaverse](https://github.com/anaverse). Independently curated. |
| Format | TypeScript monorepo (Next.js web app, CLI, core package) |
| Requirements | Node.js with pnpm; a TypeSafe API key for live audits (`jev-1.13.0` by default). Optional Anthropic, Gemini or OpenRouter keys only for the verifier. |
| License | [MIT](https://github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`packages/core/src/judge/jev.ts`](https://github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/packages/core/src/judge/jev.ts) at the pinned commit. |

## When to use

- Finding the sub-questions of a topic your site never plainly answers, so content work targets real gaps.
- Mismatch: ranking or traffic reports; it does not query real AI search engines, and the sub-questions are ones you supply.

## How it works

The crawler (robots-aware, with SSRF safety checks) extracts passages; `packages/core/src/judge/jev.ts` asks Jev typed questions for each passage and question pair, and the core turns the probabilities into the three verdicts, with caching and cost tracking. LLM judges (Claude, Gemini, OpenRouter) are only used as optional verifiers for comparison. Integration evidence: [`packages/core/src/judge/jev.ts`](https://github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/packages/core/src/judge/jev.ts).

## Get started

Replay the example offline, then add a key to audit a site from the CLI or the web form.

```sh
git clone https://github.com/anaverse/ai-search-fanout-audit.git && cd ai-search-fanout-audit
pnpm install
pnpm dev     # replays the example audit, no keys
pnpm test
cp .env.example .env   # TYPESAFE_API_KEY for live audits
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How scoring works: [github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/docs/how-scoring-works.md](https://github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/docs/how-scoring-works.md)
- Public example audit: [github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/packages/core/examples/public-example.json](https://github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/packages/core/examples/public-example.json)
- CLI: [github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/apps/cli/src/main.ts](https://github.com/anaverse/ai-search-fanout-audit/blob/7f454249ce5af1ba5de3d5bc0137803d17e180e3/apps/cli/src/main.ts)

## Limits and data handling

Crawled page passages and your questions go to TypeSafe (and to any verifier you enable). The hosted form is off unless the server has a key, and the server rate-limits audits. Verdict thresholds are the author's and validation is on the author's labelled sample.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 7f454249ce5a](https://github.com/anaverse/ai-search-fanout-audit/tree/7f454249ce5af1ba5de3d5bc0137803d17e180e3). Inspected the README, LICENSE and `packages/core/src/judge/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
