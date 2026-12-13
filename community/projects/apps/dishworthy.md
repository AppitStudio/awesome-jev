# Dishworthy (private food journal and dinner picker where Jev matches dish photos to menus, crops photos and reranks what to order)

[All projects](../README.md) · [iOS apps](README.md#ios-apps)

An iPhone app for remembering the restaurant dishes your household liked and agreeing on what to order. Snap or import a dish photo and it matches the photo to a nearby restaurant's menu; a dinner picker reranks your saved dishes as people vote Yes, No or Meh. Android is in closed beta, and there is a desktop web companion and a Chrome extension for importing DoorDash and Uber Eats orders.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://dishworthy.app) |
| Tags | `Closed source` · `Paid` · `Commercial` |
| Product homepage | [Product homepage](https://dishworthy.app) |
| Pricing and access | [Pricing](https://dishworthy.app/#pricing): 21-day free trial with no card, then $3.99/month or $39.99/year for up to two adults; saved dishes stay viewable after cancelling. iOS on the App Store; Android in closed beta. Checked 2026-12-14. |
| Jev evidence | [`privacy`](https://dishworthy.app/privacy) at the pinned source. Vendor documentation read; implementation not inspected (closed source); not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Closed source: Jev use is maker-reported (write-up and privacy policy), not verified hands-on. Commercial subscription after a 21-day trial. No relationship with the maker. Discovered via X ([post](https://x.com/dishworthyapp/status/2132226024482177214)). |
| Maintainer | Dishworthy (Matt Klein, [dishworthy.app](https://dishworthy.app)). Independently curated. |
| Format | iOS app (closed source) |
| Platform and availability | iPhone app ([App Store](https://apps.apple.com/us/app/dishworthy/id6816595289)); Android closed beta; desktop web companion and Chrome extension. |
| Jev's role | Per the maker, Jev (`jev-1.13.0` and `jev-1.14.0`) gates photos (food present, problematic image), picks which candidate menu item a photo shows, proposes square food crops, reranks dinner-picker batches from your votes and modifiers, and triages feedback. Menu text extraction uses a separate OpenAI model. |
| Requirements | An iPhone (or the Android beta) and a Dishworthy account after the trial; no API key needed. |
| License | [Proprietary (closed source)](https://dishworthy.app/privacy) |

## When to use

- Couples or households who keep ordering from the same places and want a private list of dishes worth reordering, plus a quick way to agree on dinner.
- Mismatch: public restaurant reviews or discovery of new places; it only works over dishes you have saved, and it's a paid subscription after the trial.

## How it works

The maker's write-up shows `noul` questions that gate a photo before any Places lookup, `noul` and `choice` questions that match the photo to finalist menu items, a crop box with a confidence cut-off, and reranking from swipe history. The privacy policy names TypeSafe Jev (server-side, us-central1) for recommendation, crop/role help and feedback triage. Integration evidence: [`privacy`](https://dishworthy.app/privacy).

## Get started

Install from the App Store and start the 21-day trial; the web companion handles bulk import.

```sh
# no developer install: get the iOS app
open https://apps.apple.com/us/app/dishworthy/id6816595289
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Maker's write-up, How we use TypeSafe Jev across 10+ features in Dishworthy: [dev.to/mtklein98/how-we-use-typesafe-jev-across-10-features-in-dishworthy-103h](https://dev.to/mtklein98/how-we-use-typesafe-jev-across-10-features-in-dishworthy-103h)
- Privacy policy (TypeSafe Jev section): [dishworthy.app/privacy](https://dishworthy.app/privacy)
- App Store: [apps.apple.com/us/app/dishworthy/id6816595289](https://apps.apple.com/us/app/dishworthy/id6816595289)

## Limits and data handling

Closed source, so the integration could not be inspected; Jev use is described by the maker's write-up and privacy policy, not checked hands-on. Per the privacy policy, minimized dish inputs, selected photos and feedback text go to TypeSafe, and TypeSafe processing is not described as zero-retention; menu images go to OpenAI for extraction. Paid after the trial.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [the maker's 2026-12-13 write-up and privacy policy](https://dev.to/mtklein98/how-we-use-typesafe-jev-across-10-features-in-dishworthy-103h). Closed source: the implementation could not be inspected. Read the homepage, pricing section and privacy policy (HTTP 200) and the maker's 2026-12-13 dev.to write-up; the app was not installed or run. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
