# BOOTH AISLOP Filter

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Japanese-language Chrome extension that hides apparently mass-produced 3D model listings on BOOTH, using local heuristics and Jev by default.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ok69/booth-aislop-filter-public) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/ok69/booth-aislop-filter-public](https://github.com/ok69/booth-aislop-filter-public) — source repository; run from source. |
| Pricing and access | No app purchase fee is documented; the repository explicitly grants no software license. Jev is the default model and uses the user's own key, which may incur [provider charges](https://typesafe.ai/pricing); heuristic-only and local-model modes are also available. Checked 2026-12-31. |
| Jev evidence | [extension/background.js](https://github.com/ok69/booth-aislop-filter-public/blob/cc4e9cd97cb99751005095db54e098104eee64d7/extension/background.js), [extension/rules.js](https://github.com/ok69/booth-aislop-filter-public/blob/cc4e9cd97cb99751005095db54e098104eee64d7/extension/rules.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [ok69](https://github.com/ok69). Independently curated. |
| Format | Chrome extension (Manifest V3) |
| Platform and availability | Chrome, version 0.2.2 loaded manually as an unpacked extension. |
| Jev's role | In the default hybrid mode, Jev judges listings that local heuristics could not decide. |
| Requirements | Desktop Chrome with developer mode enabled; optional TypeSafe API key or another supported model backend. |
| License | No license granted: the repository states that no software license has been selected or granted. |

## When to use

- You browse new 3D models on BOOTH and want fewer repetitive listings.
- You want to combine local filtering rules with model judgments for uncertain cases.

## How it works

Local rules flag repeated titles and frequent uploads from the same shop. In hybrid mode, uncertain listings are sent to Jev in batches. The page panel shows hidden and review counts, and users can restore individual hidden items. Alternative backends include local Laya and other APIs.

## Get started

```sh
git clone https://github.com/ok69/booth-aislop-filter-public.git
```

Open chrome://extensions, enable Developer mode, choose Load unpacked and select the extension folder. Configure a decision backend in the extension settings, then browse new 3D models on BOOTH.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/ok69/booth-aislop-filter-public/blob/cc4e9cd97cb99751005095db54e098104eee64d7/README.md)
- Jev integration: [extension/background.js](https://github.com/ok69/booth-aislop-filter-public/blob/cc4e9cd97cb99751005095db54e098104eee64d7/extension/background.js)
- Jev integration: [extension/rules.js](https://github.com/ok69/booth-aislop-filter-public/blob/cc4e9cd97cb99751005095db54e098104eee64d7/extension/rules.js)

## Limits and data handling

The output is an estimate and does not prove how a product was made. Jev receives product titles, shop names, prices, categories and page context. Connection tests also send a live request. Results are cached, by default for 24 hours.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit cc4e9cd97cb9](https://github.com/ok69/booth-aislop-filter-public/tree/cc4e9cd97cb99751005095db54e098104eee64d7). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
