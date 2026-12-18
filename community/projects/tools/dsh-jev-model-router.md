# Jev model router (DSH plugin)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

DeepSeek Harness (DSH) Host and Web Client plugin (`dsh-jev-model-router`) that routes each new user turn to a configured model using a TypeSafe Jev `Choice` decision.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shark2202/jev-model-router) |
| Maintainer | [shark2202](https://github.com/shark2202). Independently curated. |
| Format | DSH plugin bundle (`dsh-jev-model-router` npm package, JavaScript, MIT) |
| Requirements | DSH `^0.3.0-rc.2`, `@deepseek-ai/schemastery`, and `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/shark2202/jev-model-router/blob/1a8df946e9f9db2afc16feecd96cd0d7de45236f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/router.js`](https://github.com/shark2202/jev-model-router/blob/1a8df946e9f9db2afc16feecd96cd0d7de45236f/lib/router.js) at the pinned commit. |

## When to use

- Routing each new user turn in DeepSeek Harness to a cheaper or stronger model before generation starts, without re-routing after tool calls.
- Managing Jev model-routing rules directly inside the DSH Plugins UI.

## How it works

`lib/router.js` sends only the latest user message (up to 4,000 characters by default) to TypeSafe's System One API as a `Choice` question, compares the winning option's probability against `minProbability`, and calls DSH's `agent.model.select()` before the turn executes. On missing key, timeout, error, or low probability, it keeps the current model unchanged. Distinct from the existing `jev-model-router` listing and from `mroute`. Integration evidence: [`lib/router.js`](https://github.com/shark2202/jev-model-router/blob/1a8df946e9f9db2afc16feecd96cd0d7de45236f/lib/router.js).

## Get started

Install `dsh-jev-model-router` (v0.4.0 on npm) from the DSH Plugins page or clone the repository for local bundle installation, then configure `TYPESAFE_API_KEY`.

```sh
git clone https://github.com/shark2202/jev-model-router.git
cd jev-model-router
# Or add npm package 'dsh-jev-model-router' in DSH Plugins
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README (Chinese): [github.com/shark2202/jev-model-router/blob/1a8df946e9f9db2afc16feecd96cd0d7de45236f/README.md](https://github.com/shark2202/jev-model-router/blob/1a8df946e9f9db2afc16feecd96cd0d7de45236f/README.md)
- npm package: [www.npmjs.com/package/dsh-jev-model-router](https://www.npmjs.com/package/dsh-jev-model-router)

## Limits and data handling

Documentation is primarily in Chinese (the UI includes English and Chinese locales). Sends the latest user message text to the configured TypeSafe System One endpoint; fails open to the current model when unconfigured or uncertain. Not run inside DSH on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 1a8df946e9f9](https://github.com/shark2202/jev-model-router/tree/1a8df946e9f9db2afc16feecd96cd0d7de45236f). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
