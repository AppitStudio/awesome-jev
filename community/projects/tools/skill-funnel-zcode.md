# Skill Funnel by joslynSmall (a ZCode plugin that lazy-loads skills and lets Jev rerank which one fits the prompt)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A zero-dependency plugin for the ZCode coding agent that keeps dozens of `SKILL.md` files out of the startup prompt. Skills load in three tiers: path globs when a file is read or edited, explicit `@skill:` or regex triggers, and finally local BM25 candidates reranked by TypeSafe Jev (or a local OpenAI-compatible model, or BM25 only). Confident matches are injected inline, weaker ones become compact load hints, and it also emits hints for deferred MCP servers. Redacts secrets, code blocks and usernames before any outbound call and falls back to BM25 on timeout.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/joslynSmall/skill-funnel) |
| Maintainer | [joslynSmall](https://github.com/joslynSmall). Independently curated. |
| Format | Node.js ZCode plugin + MCP server (v0.2.1) |
| Requirements | ZCode with plugin marketplace access; optional `TYPESAFE_API_KEY` (env, plugin option or `~/.zcode/skill-funnel.env`) for the Jev reranker. |
| License | [MIT](https://github.com/joslynSmall/skill-funnel/blob/90a393922ea10a49520c622517c6bd7b9f1c8fca/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/reranker.mjs`](https://github.com/joslynSmall/skill-funnel/blob/90a393922ea10a49520c622517c6bd7b9f1c8fca/src/reranker.mjs) at the pinned commit. |

## When to use

- ZCode users whose skill list is hitting the eager-listing budget and getting truncated.
- Mismatch: other coding agents (it is built on ZCode's hook and plugin format), or setups that must keep prompts fully local (use the local-model or BM25 mode).

## How it works

`src/reranker.mjs` posts the redacted prompt and the BM25 shortlist to `https://api.typesafe.ai/v1/systemone` (model `jev-latest` by default) and uses the calibrated probabilities (`exists` + `best`) to decide between inline injection (score ≥ 0.75) and a `skill_load` hint (≥ 0.35); `rerankProvider` defaults to `jev`. Integration evidence: [`src/reranker.mjs`](https://github.com/joslynSmall/skill-funnel/blob/90a393922ea10a49520c622517c6bd7b9f1c8fca/src/reranker.mjs).

## Get started

Add the GitHub repository as a ZCode plugin marketplace, install Skill Funnel, and move skills into a lazy-skills folder.

```sh
# In ZCode: Plugin Marketplace → Add → Add Plugin Marketplace → joslynSmall/skill-funnel
mkdir -p ~/.zcode/lazy-skills && mv ~/.zcode/skills/* ~/.zcode/lazy-skills/
export TYPESAFE_API_KEY=...   # optional; without it, BM25 only
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (tiers, configuration): [github.com/joslynSmall/skill-funnel/blob/90a393922ea10a49520c622517c6bd7b9f1c8fca/README.md](https://github.com/joslynSmall/skill-funnel/blob/90a393922ea10a49520c622517c6bd7b9f1c8fca/README.md)
- Chinese README: [github.com/joslynSmall/skill-funnel/blob/90a393922ea10a49520c622517c6bd7b9f1c8fca/README_CN.md](https://github.com/joslynSmall/skill-funnel/blob/90a393922ea10a49520c622517c6bd7b9f1c8fca/README_CN.md)

## Limits and data handling

ZCode-specific. Redacted prompt text and skill descriptions are sent to TypeSafe when the Jev reranker is on. The official ZCode marketplace listing was still pending at review time. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 90a393922ea1](https://github.com/joslynSmall/skill-funnel/tree/90a393922ea10a49520c622517c6bd7b9f1c8fca). Inspected the README, LICENSE and `src/reranker.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
