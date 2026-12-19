# FreeRouter

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hosted BYOK AI gateway mediation layer that routes `/v1/systemone` requests for TypeSafe Jev (and other decision/chat models) across multiple providers with automatic failover.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://freerouter.com/) |
| Tags | `Closed source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://freerouter.com/) |
| Pricing and access | Free to use during the preview period per [freerouter.com](https://freerouter.com/); BYOK (you pay connected gateways such as TypeSafe, OpenRouter, Vercel, Requesty, or Ramp Router directly). Checked 2026-12-19. |
| Jev evidence | [`providers.html`](https://docs.freerouter.com/providers.html) at the pinned source. Vendor documentation read; implementation not inspected (closed source); not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Closed source. The implementation was not inspected; Jev `/v1/systemone` support is documented by the vendor. Free during preview; BYOK upstream gateway charges apply. Discovered via X ([post](https://x.com/FreeRouterAI/status/2134027527626559979)). |
| Maintainer | [Multify Inc.](https://freerouter.com/) (`@FreeRouterAI`). Independently curated. |
| Format | Hosted BYOK AI mediation layer and `/v1/systemone` router (Closed source) |
| Platform and availability | Hosted web dashboard and HTTP API (`https://api.freerouter.com/v1`) |
| Jev's role | Routes `/v1/systemone` requests for TypeSafe Jev across TypeSafe, OpenRouter, Vercel AI Gateway, Requesty, and Ramp Router with priority failover, alongside chat/responses/embeddings routing. |
| Requirements | FreeRouter account and your own API key(s) for one or more Jev-capable gateways (TypeSafe, OpenRouter, Vercel AI Gateway, Requesty, or Ramp Router). |
| License | Closed source (proprietary hosted service, © 2026 Multify Inc.) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- You want one API key (`fr_live_...`) to route System One Jev traffic across TypeSafe, OpenRouter, Vercel AI Gateway, Requesty, or Ramp Router with automatic failover.
- You want to bring your own provider keys and swap or split decision gateways from a dashboard without changing client code.

## How it works

Encrypts your provider keys per workspace and mediates `/v1/systemone` (plus chat, responses, Anthropic messages, embeddings, and images) according to priority/split rules, translating model IDs and failing over on 429, 5xx, timeout, or unsupported-parameter responses. Integration evidence: [`providers.html`](https://docs.freerouter.com/providers.html).

## Get started

Create a FreeRouter workspace, add a Jev-capable gateway key under Providers, create a `systemone`-shaped FreeRouter key, and point your client at `https://api.freerouter.com/v1`.

```sh
curl https://api.freerouter.com/v1/models \
  -H "Authorization: Bearer $FREEROUTER_API_KEY"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Decisions / System One provider documentation: [docs.freerouter.com/providers.html](https://docs.freerouter.com/providers.html)
- FreeRouter announcement post on X: [x.com/FreeRouterAI/status/2134027527626559979](https://x.com/FreeRouterAI/status/2134027527626559979)

## Limits and data handling

Closed source. The implementation was not inspected; Jev routing across TypeSafe, OpenRouter, Vercel, Requesty, and Ramp Router is documented by the vendor on docs.freerouter.com. FreeRouter states it is free during preview; BYOK inference is billed by your upstream gateways, and some gateways restrict multi-tenant BYOK routing in their terms.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [live docs 2026-12-19](https://docs.freerouter.com/providers.html). Read vendor homepage, provider documentation (docs.freerouter.com/providers.html), and X announcement; closed-source implementation and live routing were not tested on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
