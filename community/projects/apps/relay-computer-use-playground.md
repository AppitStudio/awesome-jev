# Relay by Kevin Liu (a Slack-like playground for computer-use agents where Jev can pick each action from a menu of the page's real controls)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A mock Slack-like workspace for testing computer-use agents on real interactions in isolated workspaces, with live browser replay, graders and an audit trail of every request. Generative models act on pixels, accessibility text, page JSON or an actor API; the Jev mode instead builds a menu from the visible, enabled controls (clicks, fills from literal task quotes, keys, scroll, wait, finish) and lets Jev choose one. Results, full costs and replays from the maintainer's 306 model trials are published on the site.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Kevin-Liu-01/Relay) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://relay.kevinliu.studio) |
| Pricing and access | Hosted demo is free with no account: free runs use operator-paid cheap generative routes ($0.05 per run, three attempts per network per UTC day, $5/day shared cap). Jev runs require your own TypeSafe key and are billed to your account. Checked 2026-12-10. |
| Jev evidence | [`runner/typesafe.mjs`](https://github.com/Kevin-Liu-01/Relay/blob/b03117261ed4b877bbc0b91c11c446754705e20f/runner/typesafe.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Kevin Liu (Kevin-Liu-01)](https://github.com/Kevin-Liu-01). Independently curated. |
| Format | Web app (React 19, Node 24, Playwright) |
| Platform and availability | Hosted web app (relay.kevinliu.studio) or local Node 24 + Playwright build; Docker Compose included. |
| Jev's role | Optional action policy: with your TypeSafe key, each step sends the task, the page's visible text and a deterministic menu of enabled controls to Jev as one Choice question; Relay executes only the offered action it picks and shows the returned probabilities. |
| Requirements | A browser for the hosted site; for Jev, a TypeSafe API key (catalog-returned model, normally `jev-latest`). Local builds need Node 24 and Playwright. |
| License | [MIT](https://github.com/Kevin-Liu-01/Relay/blob/b03117261ed4b877bbc0b91c11c446754705e20f/LICENSE) |

## When to use

- Comparing agent policies on the same Slack-like tasks, including a constrained Jev chooser against generative computer-use models.
- Mismatch: screenshot-grounded Jev computer use (Jev reads text only here) or tasks that need composed answers; the docs say those are rejected for Jev.

## How it works

`runner/typesafe.mjs` lists models through `GET /v1/models` and posts each step to `POST https://api.typesafe.ai/v1/systemone` as one Choice question over the generated menu; invented actions, malformed receipts and menus over 255 candidates fail closed. The maintainer's docs say the contract tests use a fake TypeSafe transport and that live Jev quality was not yet measured when the adapter was written. Integration evidence: [`runner/typesafe.mjs`](https://github.com/Kevin-Liu-01/Relay/blob/b03117261ed4b877bbc0b91c11c446754705e20f/runner/typesafe.mjs).

## Get started

Open the hosted app and connect a TypeSafe key under Connect a key, or run it locally.

```sh
git clone https://github.com/Kevin-Liu-01/Relay
cd Relay && npm install
export TYPESAFE_API_KEY=...
npm run experiment -- models typesafe
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live app: [relay.kevinliu.studio](https://relay.kevinliu.studio)
- Jev / System One notes: [github.com/Kevin-Liu-01/Relay/blob/b03117261ed4b877bbc0b91c11c446754705e20f/docs/system-one.md](https://github.com/Kevin-Liu-01/Relay/blob/b03117261ed4b877bbc0b91c11c446754705e20f/docs/system-one.md)
- Results and replays: [relay.kevinliu.studio/results](https://relay.kevinliu.studio/results)

## Limits and data handling

Jev runs send the task, visible page text, history and menu to TypeSafe from the server; keys are kept server-side. Jev-versus-generative results are a system comparison (menu construction is part of the harness), not a model-only effect. Free-tier limits are per network address.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit b03117261ed4](https://github.com/Kevin-Liu-01/Relay/tree/b03117261ed4b877bbc0b91c11c446754705e20f). Inspected the README, LICENSE and `runner/typesafe.mjs` at the pinned commit; nothing was installed or run on the review host. The hosted homepage returned HTTP 200 on 2026-12-10. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
