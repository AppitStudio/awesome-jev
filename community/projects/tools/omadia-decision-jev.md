# @idaria/decision-jev (idaria plugin, formerly @omadia/decision-jev, that lets Jev decide each chat message's route, data source, memory and evidence checks before any language-model call)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Plugin that makes Jev the decision model (`decisionModel@1`) of the idaria agent platform (formerly omadia): in one request it decides whether a message needs a language model, which read-only tool or data source can answer it, whether a learned query fits, and whether a plan is needed. It also rates recalled notes, whether a turn is worth remembering, whether evidence supports a claim and how planned rows are laid out on the canvas; when Jev fails or is unsure, the language model takes over.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/byte5ai/idaria-jev-plugin) |
| Maintainer | [byte5 GmbH](https://github.com/byte5ai). Independently curated. |
| Format | idaria model plugin (TypeScript, packaged as a zip) |
| Requirements | idaria with `@idaria/plugin-api` 1.78.0+ and `@idaria/fast-path` 0.7.0+; a TypeSafe key (or an OpenRouter, LiteLLM or Zuplo gateway). |
| License | [MIT](https://github.com/byte5ai/idaria-jev-plugin/blob/5a4c9f308be9539c3ce142060580d874dbd7fb7f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jevClient.ts`](https://github.com/byte5ai/idaria-jev-plugin/blob/5a4c9f308be9539c3ce142060580d874dbd7fb7f/src/jevClient.ts) at the pinned commit. |

## When to use

- Skip the language-model call for messages that a tool or learned query can answer, with a fallback when Jev is unsure.
- Mismatch: only works inside idaria (omadia), and the fast path's thresholds are tuned per Jev version.

## How it works

`src/jevClient.ts` builds batched typed questions for `POST {base}/v1/systemone` (default `https://api.typesafe.ai`, pinned `jev-1.14.0`, 1.5 s timeout) with a circuit breaker that pauses after three failures or on 429/401/403, and validates every answer against the requested options. Since 0.3.0 it is a `model` plugin and the only idaria plugin that talks to TypeSafe. Integration evidence: [`src/jevClient.ts`](https://github.com/byte5ai/idaria-jev-plugin/blob/5a4c9f308be9539c3ce142060580d874dbd7fb7f/src/jevClient.ts).

## Get started

From the upstream README (not run on the review host):

```sh
git clone https://github.com/byte5ai/idaria-jev-plugin.git && cd idaria-jev-plugin
npm install
npm run typecheck && npm test
npm run build && npm run package
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README with the decision tasks, settings and guardrails: [github.com/byte5ai/idaria-jev-plugin#readme](https://github.com/byte5ai/idaria-jev-plugin#readme)

## Limits and data handling

Jev receives the chat message after idaria's Privacy Shield has masked it (when one runs) plus fixed option texts, and never tool results or rows; logs hold the task, choice, confidence, time and cost, not the message. Independent project; not affiliated with TypeSafe.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 5a4c9f308be9](https://github.com/byte5ai/idaria-jev-plugin/tree/5a4c9f308be9539c3ce142060580d874dbd7fb7f). Refreshed after the upstream rename from byte5ai/omadia-jev-plugin (GitHub redirects) and the platform rename from omadia to idaria; inspected the README, LICENSE and `src/jevClient.ts` at the pinned commit; nothing was installed or run on the review host. First listed 2026-11-03. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
