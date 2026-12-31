# GO BULLET

[All projects](../README.md) · [Web apps](README.md#web-apps)

Japanese browser simulation of five-against-five shooting matches in which Jev translates a spectator's written orders into tactics for one team.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shumizu418128/go-bullet) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [GO BULLET](https://go-bullet.tari3.cc/) — hosted game; also runnable from source. |
| Pricing and access | Building from source has no documented app purchase fee; no license file, so reuse terms are unverified. The game runs without a key; giving orders locally needs your own TypeSafe key, and those calls may incur [provider charges](https://typesafe.ai/pricing). The hosted version's operator supplies the proxy; its pricing was not separately verified. Checked 2026-12-31. |
| Jev evidence | [worker/index.js](https://github.com/shumizu418128/go-bullet/blob/9a4dc52aa6c67ab6425fc04e128805bfca6c0368/worker/index.js), [site/go_bullet/orders.py](https://github.com/shumizu418128/go-bullet/blob/9a4dc52aa6c67ab6425fc04e128805bfca6c0368/site/go_bullet/orders.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [shumizu418128](https://github.com/shumizu418128). Independently curated. |
| Format | Web game (Rust, Python/Pyxel, JavaScript) |
| Platform and availability | Web browser; [hosted game](https://go-bullet.tari3.cc/) or run from source. |
| Jev's role | Optional. When the player writes an order for the red team, jev-latest scores the order across five tactical dimensions: spacing, holding the center, pushing, flanking and retreating. |
| Requirements | Node.js 22.19 or later; pnpm; uv for tests; optional TypeSafe API key. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to see how written coaching instructions change a simulated team match.
- You need an example of separating model judgments from the question of whether an instruction mentioned a topic.

## How it works

Matches are simulated in the browser with Rust compiled to WebAssembly and a Pyxel interface. An order of up to 200 characters goes through a proxy to Jev, which rates each tactic and whether the order directly addresses it. The proxy keeps the API key private and applies rate limits. Missing keys, exceeded limits and upstream errors return an error without applying an order.

## Get started

```sh
git clone https://github.com/shumizu418128/go-bullet.git
cd go-bullet
pnpm install
pnpm dev
```

Open <http://localhost:5180>. To try orders, put TYPESAFE_API_KEY in .env and run pnpm dev --env-file .env.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/shumizu418128/go-bullet/blob/9a4dc52aa6c67ab6425fc04e128805bfca6c0368/README.md)
- site/guide.py: [site/guide.py](https://github.com/shumizu418128/go-bullet/blob/9a4dc52aa6c67ab6425fc04e128805bfca6c0368/site/guide.py)
- Jev integration: [worker/index.js](https://github.com/shumizu418128/go-bullet/blob/9a4dc52aa6c67ab6425fc04e128805bfca6c0368/worker/index.js)
- Jev integration: [site/go_bullet/orders.py](https://github.com/shumizu418128/go-bullet/blob/9a4dc52aa6c67ab6425fc04e128805bfca6c0368/site/go_bullet/orders.py)

## Limits and data handling

The interface is in Japanese. Only written orders are sent to TypeSafe. Settings and recent replays are stored in the browser, and reloading the page discards the current match. The configured deployment limit is 6 orders per person per minute and 300 per day overall.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 9a4dc52aa6c6](https://github.com/shumizu418128/go-bullet/tree/9a4dc52aa6c67ab6425fc04e128805bfca6c0368). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
