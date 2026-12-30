# Osso

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Chrome extension that asks Jev which sentences of a web page are relevant and visibly strikes through the rest.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Fars29/osso) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [github.com/Fars29/osso](https://github.com/Fars29/osso) — source repository; run from source. |
| Pricing and access | Free extension, as stated in the [project README](https://github.com/Fars29/osso); requires your own TypeSafe API key, and Jev requests may incur [provider charges](https://typesafe.ai/pricing). Checked 2026-12-30. |
| Jev evidence | [src/background/api.ts](https://github.com/Fars29/osso/blob/f6cb5ab4d14af7be30ed1e6ddd9b151e4293dc8c/src/background/api.ts), [src/shared/constants.ts](https://github.com/Fars29/osso/blob/f6cb5ab4d14af7be30ed1e6ddd9b151e4293dc8c/src/shared/constants.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [Fars29](https://github.com/Fars29). Independently curated. |
| Format | Browser extension (TypeScript) |
| Platform and availability | Chrome; other Chromium browsers should work according to the author. Available from the Chrome Web Store and as a downloadable prebuilt release. |
| Jev's role | Asks jev-latest whether each sentence, with neighboring context, carries what the reader came for; a local slider controls which sentences are struck through. |
| Requirements | Chrome or another Chromium browser; TypeSafe API key. |
| License | [GPL-3.0](https://github.com/Fars29/osso/blob/f6cb5ab4d14af7be30ed1e6ddd9b151e4293dc8c/LICENSE) |

## When to use

- You want to skim long articles while keeping the original text available.
- You want to highlight specific topics or facts within a page.

## How it works

After the user agrees to send data, Osso splits a page's main text into sentences and batches questions to TypeSafe's System One API. Less relevant sentences are greyed and struck through rather than removed. Users can restore sentences, keep specified topics, request highlights and disable the extension on individual sites.

## Get started

Install Osso from the [Chrome Web Store](https://chromewebstore.google.com/detail/mgcdfgghooledbgijbkpbffgbkejejce), or download the [latest release](https://github.com/Fars29/osso/releases/latest), unpack it and load the folder through chrome://extensions with Developer mode and Load unpacked. Add your TypeSafe key on the welcome page, agree to the disclosure and choose whether it reads every page or only when clicked.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Fars29/osso/blob/f6cb5ab4d14af7be30ed1e6ddd9b151e4293dc8c/README.md)
- Jev integration: [src/background/api.ts](https://github.com/Fars29/osso/blob/f6cb5ab4d14af7be30ed1e6ddd9b151e4293dc8c/src/background/api.ts)
- Jev integration: [src/shared/constants.ts](https://github.com/Fars29/osso/blob/f6cb5ab4d14af7be30ed1e6ddd9b151e4293dc8c/src/shared/constants.ts)

## Limits and data handling

Sends page titles, main text and your rules to TypeSafe. The privacy checks that skip sensitive pages are heuristics, so use click-only mode for private reading. The author notes that Osso can strike a sentence the reader needed; holding Shift restores everything temporarily.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit f6cb5ab4d14a](https://github.com/Fars29/osso/tree/f6cb5ab4d14af7be30ed1e6ddd9b151e4293dc8c). Inspected the upstream README, LICENSE (GPL-3.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
