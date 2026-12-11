# GTM voices tracker by Adam Schoenfeld (563 go-to-market people moving from LinkedIn to X, tagged by Jev)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A live, filterable list of go-to-market voices sorted into Ramping on X, Steady mix and LinkedIn focused, with a composite X score, X and LinkedIn metrics and export. Jev reads each person's bio and recent posts and picks the tags (Mktg, Sales, RevOps, GTM Eng, GTM Tech, AI x GTM); Apify pulls the posts.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://adamgtm.com/gtm-twitter) |
| Tags | `Closed source` · `Free` |
| Product homepage | [GTM voices tracker by Adam Schoenfeld](https://adamgtm.com/gtm-twitter) |
| Pricing and access | Public page, no account needed; filter and export are free. Checked 2026-12-12. |
| Jev evidence | The page's How it works panel says Jev "reads each person's bio and recent posts and picks the tags", and the author [posted on X](https://x.com/schoeny/status/2131433800379117696) that Jev did the tagging. Closed source; the implementation was not inspected. |
| Disclosure | Closed source: the implementation could not be inspected; Jev use comes from the page's own "How it works" text and the author's X post. Free public page; no relationship with the maintainer. AI-assisted catalog review; listing is not an endorsement. Discovered via X ([post](https://x.com/schoeny/status/2131433800379117696)). |
| Maintainer | Adam Schoenfeld ([@schoeny](https://x.com/schoeny), [adamgtm.com](https://adamgtm.com)). Independently curated. |
| Format | Hosted web page |
| Platform and availability | Any modern browser. |
| Jev's role | Tags each listed person from their bio and recent posts into six GTM role tags used by the filters (per the page and the author). |
| Requirements | A browser. |
| License | Proprietary hosted page; no public source. |

## When to use

- Finding GTM practitioners active on X by role, and a small real-world example of Jev as a tagger over public profiles.
- Mismatch: complete coverage (people are added by reply or curation) or self-hosting.

## How it works

Per the page's How it works panel: Apify pulls posts, Jev reads each person's bio and recent posts and picks the tags, and readers can reply on X to correct a wrong tag. Built with Claude Code. Questions and thresholds were not published.

## Get started

Open the page, filter by tag or group, or follow the companion X list.

## Examples and demos

- Live list: [adamgtm.com/gtm-twitter](https://adamgtm.com/gtm-twitter)
- Author's X post (v2): [x.com/schoeny/status/2131433800379117696](https://x.com/schoeny/status/2131433800379117696)

## Limits and data handling

Closed source. Tags are model-assigned from public bios and posts and can be wrong; the page asks people to reply to fix them. Metrics methodology is described on the page; not verified here.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia). Closed source: the implementation could not be inspected. Read the live page and its How it works panel, and the author's X post; Jev tagging is author-reported, not observed. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
