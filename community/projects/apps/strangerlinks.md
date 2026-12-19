# StrangerLinks

[All projects](../README.md) · [Web apps](README.md#web-apps)

Free, no-account web app for swapping curated websites with strangers, using Jev (via OpenRouter) to screen submissions for phishing and dangerous downloads alongside GPT moderation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://strangerlinks.online/) |
| Tags | `Closed source` · `Free` |
| Product homepage | [Product homepage](https://strangerlinks.online/) |
| Pricing and access | Free web app with no account required per [strangerlinks.online](https://strangerlinks.online/). Checked 2026-12-19. |
| Jev evidence | [`strangerlinks.online`](https://strangerlinks.online/) at the pinned source. Vendor documentation read; implementation not inspected (closed source); not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Closed source. The implementation was not inspected; Jev threat-screening use is documented on the live site and creator's X post. Discovered via X ([post](https://x.com/stranger_links/status/2134055948755017748)). |
| Maintainer | [StrangerLinks](https://strangerlinks.online/) (`@stranger_links`). Independently curated. |
| Format | Public consumer web app (Closed source) |
| Platform and availability | Web app (desktop and mobile browsers, installable as home-screen shortcut) |
| Jev's role | Screens submitted URLs, page excerpts, and screenshots (via OpenRouter) with Jev for phishing and dangerous downloads, while GPT checks age suitability and sharing rules. |
| Requirements | Any modern web browser; no account or API key required. |
| License | Closed source (public web app; no public repository) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- You want to see a live consumer web app combining Jev threat screening with GPT content-policy checks in a public moderation queue.
- You want to submit a public webpage and receive a random curated link from another visitor without creating an account.

## How it works

Before a submitted URL enters the swap queue, StrangerLinks checks the domain with Cloudflare and sends the URL, page excerpts, and optional screenshots to OpenRouter where Jev checks for phishing and dangerous downloads and GPT checks suitability for a 13-year-old and sharing rules. Integration evidence: [`strangerlinks.online`](https://strangerlinks.online/).

## Get started

Visit strangerlinks.online in a browser, submit a public website you like, and open the link a stranger left for you.

```sh
# Web app — open in browser:
open https://strangerlinks.online/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live web app and moderation disclosure: [strangerlinks.online/](https://strangerlinks.online/)
- Creator update on Jev + GPT screenshot moderation: [x.com/stranger_links/status/2134055948755017748](https://x.com/stranger_links/status/2134055948755017748)

## Limits and data handling

Closed source. The implementation was not inspected; Jev and GPT moderation roles are documented on the live homepage and creator's X post. Automated filters can miss unsafe third-party websites; treat swapped links as untrusted.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [live site 2026-12-19](https://strangerlinks.online/). Read live homepage (strangerlinks.online) and creator X post; closed-source backend and live link submission were not tested on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
