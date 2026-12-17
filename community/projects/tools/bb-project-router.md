# Project Router by calionauta (BB plugin where Jev picks the project for a new thread as you type)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A BB plugin that matches the prompt you are typing to one of your projects and sets the project picker before you send, with a card showing the choice and its confidence. Below the threshold it offers the top two projects as buttons, and it can optionally suggest recent local git repos that aren't BB projects yet. It never sends the thread for you.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/calionauta/bb-plugin-project-router) |
| Maintainer | [calionauta](https://github.com/calionauta). Independently curated. |
| Format | BB plugin (TypeScript, BB 0.52+) |
| Requirements | BB 0.52 or later and a TypeSafe key (the default endpoint is `https://api.typesafe.ai/v1` with `jev-latest`; any gateway that speaks the same API can be set). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server.ts`](https://github.com/calionauta/bb-plugin-project-router/blob/19c7021c6fe8801b381dd898a02153eaecdcf6b6/server.ts) at the pinned commit. |

## When to use

- You use BB with several projects and often start threads in the wrong one.
- Mismatch: if prompts must stay local; drafts and project names go to the decision endpoint.

## How it works

`server.ts` posts the draft and your project list to `{baseUrl}/systemone` as a Choice question and applies the answer when it clears the confidence threshold (0.8 by default). The key is stored as a BB plugin secret. Integration evidence: [`server.ts`](https://github.com/calionauta/bb-plugin-project-router/blob/19c7021c6fe8801b381dd898a02153eaecdcf6b6/server.ts).

## Get started

Install the plugin from its GitHub URL, then set the endpoint, model and key in Settings.

```sh
bb plugin install https://github.com/calionauta/bb-plugin-project-router
bb plugin config project-router set autoPick true   # optional
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Settings reference: [github.com/calionauta/bb-plugin-project-router/blob/19c7021c6fe8801b381dd898a02153eaecdcf6b6/README.md#setup](https://github.com/calionauta/bb-plugin-project-router/blob/19c7021c6fe8801b381dd898a02153eaecdcf6b6/README.md#setup)

## Limits and data handling

Your draft prompt and project names (and, if enabled, local repo names, remotes and README excerpts) go to the configured endpoint. While a decision is pending, sending waits about a second by default. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit 19c7021c6fe8](https://github.com/calionauta/bb-plugin-project-router/tree/19c7021c6fe8801b381dd898a02153eaecdcf6b6). Inspected the README, repository root (no LICENSE file) and `server.ts` at the pinned commit; not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
