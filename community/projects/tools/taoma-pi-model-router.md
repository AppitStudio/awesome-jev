# Model Router for Pi by TAOMA-06 (single-file Pi extension where Jev picks the ChatGPT model, reasoning effort and context budget per task)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An unofficial Pi coding-agent extension that adds a virtual `router/auto` model. For each new request Jev 1.14 chooses among four ChatGPT-subscription models, a reasoning effort and a context budget; tool follow-ups can step up or keep the choice, and `/jev-why` shows recent routing. Without Jev or on failure it falls back to a fixed default. README in Chinese with an English summary.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/TAOMA-06/model-router) |
| Maintainer | [TAOMA-06](https://github.com/TAOMA-06). Independently curated. |
| Format | Pi extension (TypeScript, single file) |
| Requirements | Node.js 22.22+ and Pi 1.10.x; a ChatGPT subscription signed in through Pi's `/login`; TypeSafe configured in Pi (`/login` → TypeSafe) for routing. |
| License | [MIT](https://github.com/TAOMA-06/model-router/blob/577017a4e75b96d0cd7db74c1d7220d91699041d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`index.ts`](https://github.com/TAOMA-06/model-router/blob/577017a4e75b96d0cd7db74c1d7220d91699041d/index.ts) at the pinned commit. |

## When to use

- Pi users on a ChatGPT subscription who want Jev to decide when a task needs the strongest model or a cheaper one.
- Mismatch: OpenAI API-key-only setups; generation needs a ChatGPT subscription login, and Jev classification is billed separately by TypeSafe.

## How it works

`index.ts` looks up Pi's built-in `typesafe` classifier (`api.typesafe.ai/v1/`) and calls it with `jev-1.14.0`, sending a truncated task description, skill names, context size, candidate models, current effort and recent tool outcomes; Pi validates the chosen model and effort. Routing has a 2-second budget and no retry. Integration evidence: [`index.ts`](https://github.com/TAOMA-06/model-router/blob/577017a4e75b96d0cd7db74c1d7220d91699041d/index.ts).

## Get started

Install from Git in Pi and pick the virtual model.

```sh
pi install git:github.com/TAOMA-06/model-router
pi --model router/auto
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Router tests: [github.com/TAOMA-06/model-router/blob/577017a4e75b96d0cd7db74c1d7220d91699041d/router.test.mjs](https://github.com/TAOMA-06/model-router/blob/577017a4e75b96d0cd7db74c1d7220d91699041d/router.test.mjs)
- README (data boundary section): [github.com/TAOMA-06/model-router/blob/577017a4e75b96d0cd7db74c1d7220d91699041d/README.md](https://github.com/TAOMA-06/model-router/blob/577017a4e75b96d0cd7db74c1d7220d91699041d/README.md)

## Limits and data handling

Truncated task text and recent tool metadata go to TypeSafe for each routed turn. Tests use mock classifications and do not measure routing quality. Not affiliated with Pi, OpenAI or TypeSafe.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 577017a4e75b](https://github.com/TAOMA-06/model-router/tree/577017a4e75b96d0cd7db74c1d7220d91699041d). Inspected the README, LICENSE status and `index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
