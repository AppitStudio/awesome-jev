# Future Forge

[All projects](../README.md) · [Web apps](README.md#web-apps)

Emerging-technology inventing web app where you design local solutions to real-world crises while Jev evaluates whether the required technology is ready today.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/warmersun/future-forge) |
| Tags | `Open source` · `Freemium` · `Commercial` · `BYOK` |
| Product homepage | [Product homepage](https://warmersun.com/) |
| Pricing and access | Hosted app at [warmersun.com](https://warmersun.com/) offers a Free tier (sign-in, no card required) and a $20 prepaid pay-as-you-go Premium top-up (optional Premium Content packs planned at $48/month or $480/year); self-hosting is free under GPL-3.0-or-later with your own Grok and TypeSafe API keys. Checked 2026-12-18. |
| Jev evidence | [`js/server/typesafe-client.mjs`](https://github.com/warmersun/future-forge/blob/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10/js/server/typesafe-client.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Commercial freemium hosted service alongside GPL-3.0-or-later source code; check current pricing at warmersun.com. Discovered via X ([post](https://x.com/WarmerSun/status/2133790015419482247)). |
| Maintainer | [warmersun](https://github.com/warmersun). Independently curated. |
| Format | Web app (Node.js server + browser UI, GPL-3.0-or-later) |
| Platform and availability | Web browser (hosted at warmersun.com or self-hosted) |
| Jev's role | Evaluates technology readiness and pathway timing decisions (`jev-latest` via TypeSafe System One API); an AI co-inventor (Grok) handles interactive prose and tutoring. |
| Requirements | Warmer Sun Cloud sign-in for hosted access; Node.js plus `TYPESAFE_API_KEY` (or `FF_TYPESAFE_API_KEY`) and a Grok key/subscription for self-hosting. |
| License | [GPL-3.0-or-later](https://github.com/warmersun/future-forge/blob/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10/LICENSE.md) |

## When to use

- Practicing emerging-technology literacy by inventing concrete local pathways rather than reading static summaries.
- Combining a generative AI co-inventor with a typed Jev readiness evaluator on pathway timing.

## How it works

`js/server/typesafe-client.mjs` and `js/server/jev-evaluator.mjs` send structured pathway state to TypeSafe's System One API (defaulting to `jev-latest` via `FF_TYPESAFE_API_KEY` or `TYPESAFE_API_KEY`) to evaluate whether the needed technologies are ready in the current year. Separate generative AI calls (Grok) power the interactive co-inventor, challengers, and lesson tutor. Integration evidence: [`js/server/typesafe-client.mjs`](https://github.com/warmersun/future-forge/blob/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10/js/server/typesafe-client.mjs).

## Get started

Try the hosted app at [warmersun.com](https://warmersun.com/), or clone the repository and configure your environment from `.env.example` to self-host.

```sh
git clone https://github.com/warmersun/future-forge.git
cd future-forge
cp .env.example .env
# Set TYPESAFE_API_KEY (or FF_TYPESAFE_API_KEY) and Grok credentials per README.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Product homepage and pricing: [warmersun.com/](https://warmersun.com/)
- Repository README: [github.com/warmersun/future-forge/blob/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10/README.md](https://github.com/warmersun/future-forge/blob/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10/README.md)
- Jev evaluator module: [github.com/warmersun/future-forge/blob/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10/js/server/jev-evaluator.mjs](https://github.com/warmersun/future-forge/blob/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10/js/server/jev-evaluator.mjs)

## Limits and data handling

GPL-3.0-or-later covers the program code; quest packages, collector cards, and author-written content are licensed separately (see `LICENSE.md` and `COMMERCIAL.md`). Hosted access is a commercial freemium service; self-hosting requires external Grok and TypeSafe API calls that send user pathway text to those providers.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit c8ca0feb0fa3](https://github.com/warmersun/future-forge/tree/c8ca0feb0fa365828cc3ff2c2e13730735c1ca10). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
