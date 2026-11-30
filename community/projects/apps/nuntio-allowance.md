# Allowance by Sele / Nuntio (personal agent with an allowance on a Fly.io Sprite: the model proposes, your rules decide, Jev checks it is what you asked for)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Personal agent that lives on a Fly.io Sprite. You ask in plain words, an Ollama model proposes an action, a rulebook the model cannot see decides it (caps, merchants, a $500 hard limit no approval can lift), and Jev scores whether the proposed action is what you actually asked for, so a same-price swap (a notebook for headphones) waits for you. Anything outside the rules waits for approval and every action leaves a receipt. No API keys on the Sprite; services go through Sprites connectors. Built for Fly.io Hacksgiving 2026; demo purchases are in test mode.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/SeventhOdyssey71/nuntio-allowance) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://nuntio.finance) |
| Pricing and access | Free MIT source; you run it on your own Fly.io Sprite with your own Ollama Cloud and TypeSafe connectors (purchases in the demo use test mode). Checked 2026-11-30. |
| Jev evidence | [`server.mjs`](https://github.com/SeventhOdyssey71/nuntio-allowance/blob/9a88d78c4019fb514362981b447ba33ca2b06dd1/server.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/nuntiofinance/status/2127293533488910747)). |
| Maintainer | [Sele (SeventhOdyssey71)](https://github.com/SeventhOdyssey71). Independently curated. |
| Format | Node.js server and web UI for Fly.io Sprites |
| Platform and availability | Web app and agent on a Fly.io Sprite. |
| Jev's role | Jev checks the proposed action matches your request; deterministic rules decide everything else. |
| Requirements | A Fly.io Sprite and the `sprite` CLI; Ollama Cloud and TypeSafe Sprites connectors (Apify, Pinecone, Box optional). |
| License | [MIT](https://github.com/SeventhOdyssey71/nuntio-allowance/blob/9a88d78c4019fb514362981b447ba33ca2b06dd1/LICENSE) |

## When to use

- People who want an agent that can act on purchases or errands only inside limits they set.
- Mismatch: real-money use without review; demo payments are test mode.

## How it works

`server.mjs` posts the request and proposed action to TypeSafe's `/v1/systemone` through the Sprites connector and gates the action on the intent probability. Integration evidence: [`server.mjs`](https://github.com/SeventhOdyssey71/nuntio-allowance/blob/9a88d78c4019fb514362981b447ba33ca2b06dd1/server.mjs).

## Get started

Install the Sprites CLI, add the connectors in the Fly.io dashboard, then run the setup script.

```sh
curl https://sprites.dev/install.sh | bash && sprite login
git clone https://github.com/SeventhOdyssey71/nuntio-allowance && cd nuntio-allowance
./setup-sprite.sh
sprite proxy -s nuntio-allowance 8080
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- 45-second demo: [github.com/SeventhOdyssey71/nuntio-allowance/releases/download/v1.0/allowance-demo.mp4](https://github.com/SeventhOdyssey71/nuntio-allowance/releases/download/v1.0/allowance-demo.mp4)

## Limits and data handling

Requests and proposed actions go to Ollama Cloud and TypeSafe through the connectors. Hackathon project.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 9a88d78c4019](https://github.com/SeventhOdyssey71/nuntio-allowance/tree/9a88d78c4019fb514362981b447ba33ca2b06dd1). Inspected the README, LICENSE and `server.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
