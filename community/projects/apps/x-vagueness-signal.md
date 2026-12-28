# X Vagueness Signal

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Firefox extension that classifies loaded posts and comments on x.com and twitter.com as vague or not vague with TypeSafe Jev (typesafe/jev-1.16) through OpenRouter, and shows the signal at the start of each post.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AlJ95/x-vagueness-signal) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/AlJ95/x-vagueness-signal](https://github.com/AlJ95/x-vagueness-signal) — source repository; run from source. |
| Pricing and access | Free to build from source. No LICENSE file at the reviewed commit, so reuse terms are unverified. Needs your own OpenRouter API key. Checked 2026-12-28. |
| Jev evidence | [background.js](https://github.com/AlJ95/x-vagueness-signal/blob/fb1bfb05e08e45bbb19dfb23325fce98df46721f/background.js), [content.js](https://github.com/AlJ95/x-vagueness-signal/blob/fb1bfb05e08e45bbb19dfb23325fce98df46721f/content.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [AlJ95](https://github.com/AlJ95). Independently curated. |
| Format | Firefox extension (JavaScript) |
| Platform and availability | Firefox; loaded temporarily from about:debugging or installed as described in the README. |
| Jev's role | background.js sends each post's text to the OpenRouter Decisions endpoint with model typesafe/jev-1.16 and a typed noul question; the content script shows a question mark for vague, a check mark for not vague, and status icons while pending or failed. |
| Requirements | Firefox; an OpenRouter API key. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want a quick visual hint about vaguely worded posts while reading X in Firefox.

## How it works

The extension reads the text of loaded posts and comments and asks Jev one yes/no question about vagueness. Vague posts are also greyed out slightly; hovering shows the probability. Posts without readable text are marked vague.

## Get started

Open about:debugging in Firefox, load the extension temporarily, and save an OpenRouter key in its settings. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/AlJ95/x-vagueness-signal/blob/fb1bfb05e08e45bbb19dfb23325fce98df46721f/README.md)
- Jev integration: [background.js](https://github.com/AlJ95/x-vagueness-signal/blob/fb1bfb05e08e45bbb19dfb23325fce98df46721f/background.js)
- Jev integration: [content.js](https://github.com/AlJ95/x-vagueness-signal/blob/fb1bfb05e08e45bbb19dfb23325fce98df46721f/content.js)

## Limits and data handling

No LICENSE file at the reviewed commit. Post text goes to OpenRouter and TypeSafe's model, and calls may incur charges. A "not vague" mark is not a truth check, as the README notes. The README is in German.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit fb1bfb05e08e](https://github.com/AlJ95/x-vagueness-signal/tree/fb1bfb05e08e45bbb19dfb23325fce98df46721f). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
