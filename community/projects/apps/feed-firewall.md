# Feed Firewall

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Chrome, Brave and Edge extension that has an AI model read the posts in your X feed and hides, labels, stamps, blurs or collapses the ones you describe in plain words; TypeSafe Jev is one of the judge options.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/monst3r99/epic_twitter_extension) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [github.com/monst3r99/epic_twitter_extension](https://github.com/monst3r99/epic_twitter_extension) — source repository; run from source. |
| Pricing and access | Free (MIT), loaded unpacked. AI judging needs your own provider key or plan unless you use rules only. Checked 2026-12-28. |
| Jev evidence | [extension/background/backends.js](https://github.com/monst3r99/epic_twitter_extension/blob/5d917b07dc6e14930fa66c18ae302a86d6b6229f/extension/background/backends.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [monst3r99](https://github.com/monst3r99). Independently curated. |
| Format | Browser extension (JavaScript), MIT |
| Platform and availability | Chrome, Brave or Edge; installed unpacked from the downloaded repository. |
| Jev's role | Optional judge. extension/background/backends.js includes a Jev backend that sends posts to `https://api.typesafe.ai/v1/systemone` with the user's TypeSafe key (or the same model through Cloudflare Workers AI); other judges are Claude, OpenAI-compatible APIs, a local model, or rules only. |
| Requirements | A Chromium browser; a TypeSafe API key if you choose the Jev judge. |
| License | [MIT](https://github.com/monst3r99/epic_twitter_extension/blob/5d917b07dc6e14930fa66c18ae302a86d6b6229f/LICENSE) |

## When to use

- You want to hide kinds of X posts you describe in plain words.
- You want a feed filter where Jev is one selectable judge.

## How it works

You write what you do not want, such as "crypto shilling" or "rage bait". The chosen judge scores each post, and matching posts are hidden, labelled, stamped, blurred or collapsed before X draws them, with the reason and score shown.

## Get started

Download the repository ZIP, open the extensions page, enable Developer mode and load the extension folder unpacked. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/monst3r99/epic_twitter_extension/blob/5d917b07dc6e14930fa66c18ae302a86d6b6229f/README.md)
- Jev integration: [extension/background/backends.js](https://github.com/monst3r99/epic_twitter_extension/blob/5d917b07dc6e14930fa66c18ae302a86d6b6229f/extension/background/backends.js)

## Limits and data handling

Jev is one of several judges, not required. Posts sent for judging go to the chosen provider, and calls may incur charges. The repository name differs from the product name Feed Firewall.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit 5d917b07dc6e](https://github.com/monst3r99/epic_twitter_extension/tree/5d917b07dc6e14930fa66c18ae302a86d6b6229f). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
