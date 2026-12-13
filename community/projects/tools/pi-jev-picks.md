# pi-jev-picks by wayne930242 (pi extension where Jev picks the thinking level for each prompt)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A pi coding-agent extension: when you send a prompt, it asks Jev one choice question about how much reasoning the request needs (`low`, `medium`, `high` or `xhigh`) and sets pi's thinking level, without switching the live model. The footer shows the applied level and Jev's probability, Shift+Tab or `/auto-thinking off` hands control back, and other packages can define their own pickers. Published on npm as `pi-jev-picks`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wayne930242/pi-jev-picks) |
| Maintainer | [wayne930242](https://github.com/wayne930242). Independently curated. |
| Format | pi extension (TypeScript, npm package) |
| Requirements | pi with a TypeSafe or OpenRouter provider configured (the picker tries `typesafe/jev-latest`, then `openrouter/typesafe/jev-1.13`). |
| License | [MIT](https://github.com/wayne930242/pi-jev-picks/blob/7af2e8803fb04b5ceaacc284fb3153f413abbbc2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/thinking.ts`](https://github.com/wayne930242/pi-jev-picks/blob/7af2e8803fb04b5ceaacc284fb3153f413abbbc2/src/thinking.ts) at the pinned commit. |

## When to use

- pi users who want cheap automatic thinking-level selection per prompt instead of a fixed effort setting.
- Mismatch: workflows that need a model switch rather than a thinking-level change, or prompts you don't want sent to a decision model.

## How it works

`src/thinking.ts` defines the thinking picker: a cleaned copy of the request (up to 2,000 characters) goes to the first Jev route with credentials through pi's decision-model support, and the winning criterion maps to a thinking level that pi caps at what the current model supports. Subagents can classify a declared solution space once instead. Integration evidence: [`src/thinking.ts`](https://github.com/wayne930242/pi-jev-picks/blob/7af2e8803fb04b5ceaacc284fb3153f413abbbc2/src/thinking.ts).

## Get started

Install from npm inside pi.

```sh
pi install npm:pi-jev-picks
pi   # then send a prompt; the footer shows e.g. auto:high (Jev 0.80)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Thinking picker: [github.com/wayne930242/pi-jev-picks/blob/7af2e8803fb04b5ceaacc284fb3153f413abbbc2/src/thinking.ts](https://github.com/wayne930242/pi-jev-picks/blob/7af2e8803fb04b5ceaacc284fb3153f413abbbc2/src/thinking.ts)
- Picker tests: [github.com/wayne930242/pi-jev-picks/blob/7af2e8803fb04b5ceaacc284fb3153f413abbbc2/tests/picker.test.ts](https://github.com/wayne930242/pi-jev-picks/blob/7af2e8803fb04b5ceaacc284fb3153f413abbbc2/tests/picker.test.ts)
- npm package: [www.npmjs.com/package/pi-jev-picks](https://www.npmjs.com/package/pi-jev-picks)

## Limits and data handling

Up to 2,000 characters of each cleaned prompt go to TypeSafe (or to OpenRouter on the fallback route). The chosen level is a model judgement; pi limits it to what the active model supports. Version 0.2.0, created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 7af2e8803fb0](https://github.com/wayne930242/pi-jev-picks/tree/7af2e8803fb04b5ceaacc284fb3153f413abbbc2). Inspected the README, LICENSE and `src/thinking.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
