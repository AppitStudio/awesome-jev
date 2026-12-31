# Crammed

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hosted flashcard service that uses Jev to offer subject-specific symbol keys and to rank plausible wrong answers during study.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://crammed.study/) |
| Tags | `Closed source` · `Freemium` · `Commercial` |
| Product homepage | [Crammed](https://crammed.study/) |
| Pricing and access | All study modes are free; a free account is required for the Jev features. An optional paid Early Founder plan adds extras; see [Crammed pricing](https://crammed.study/pricing). Commercial service with an optional paid plan; this is not an endorsement. Checked 2026-12-31. |
| Jev evidence | Vendor documentation: [Jev Adaptive UI](https://crammed.study/jev-adaptive-ui) and [Crammed privacy policy](https://crammed.study/privacy); also described in the [author's X post](https://x.com/Avisolei/status/2138414980747993106). Implementation not inspected. |
| Disclosure | Closed source; the implementation was not inspected. Jev use is documented by the vendor. Commercial product with an optional paid plan. AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Discovered via X ([post](https://x.com/Avisolei/status/2138414980747993106)). |
| Maintainer | Crammed; the adaptive UI page credits Alex Cortina. Independently curated. |
| Format | Hosted web app |
| Platform and availability | Hosted web app; the privacy policy also refers to mobile apps. |
| Jev's role | For signed-in users, Jev classifies a flashcard set to choose useful on-screen symbols, and ranks possible wrong answers in Learn and Test. The vendor says these requests go through OpenRouter. |
| Requirements | Web browser; a free Crammed account for the Jev features. No user API key is needed. |
| License | Proprietary hosted service; see [Terms](https://crammed.study/terms). |

## When to use

- You create flashcards with symbols that are difficult to type.
- You want free flashcard study with answer choices drawn from your own deck.

## How it works

According to Crammed's documentation, when a signed-in user creates a set, the title and up to 12 cards are sent to Jev to determine which hard-to-type letters and symbols to show. During signed-in Learn and Test sessions, Jev ranks candidate cards as wrong answers. Displayed answers come from the user's deck. Claude from Anthropic is used separately for suggested wrong answers that the user requests while writing a card.

## Get started

Sign in at [Crammed](https://crammed.study/), create a set about a subject such as chemistry, physics, music or mathematics, and use the symbol keys that appear. The vendor's [adaptive keyboard page](https://crammed.study/jev-adaptive-ui) shows the feature.

Not run on the review host.

Not run on the review host.

## Examples and demos

- [Jev Adaptive UI for flashcards](https://crammed.study/jev-adaptive-ui): vendor demonstration of the adaptive symbol keys.

## Limits and data handling

Closed source; the implementation was not inspected and all Jev behavior described here is vendor-reported. Card text is sent to TypeSafe through OpenRouter for signed-in users; the privacy policy says account identifiers are not included and guests' cards are not sent. Every set has a public page, so check the privacy policy before adding personal content.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) by reading the public homepage, adaptive UI page, pricing page and privacy policy, and the author's X post. The implementation, signed-in workflow and live inference were not inspected or run. AI-assisted review.
