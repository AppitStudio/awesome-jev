# Suddenly

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Comic maker for the Mac that turns photos or drawings and a text script into lettered pages, with optional Jev assistance for dialogue delivery and picture matching.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tiagoantunespt/suddenly) |
| Tags | `Open source` · `Free source build` · `Commercial` |
| Product homepage | [github.com/tiagoantunespt/suddenly](https://github.com/tiagoantunespt/suddenly) — source repository; run from source. |
| Pricing and access | Free to build from source under MIT. Manual comic making needs no AI. Optional Jev features use your own TypeSafe key, and OpenRouter keys are used for script writing and drawing; both may incur [provider charges](https://typesafe.ai/pricing). A separate hosted plan pays for writing and drawing on Suddenly's server after a few free uses; see the [plan definitions](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/server/plans.toml). Commercial service; this is not an endorsement. Checked 2026-12-31. |
| Jev evidence | [Sources/ComicCore/AI/Director.swift](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/Sources/ComicCore/AI/Director.swift), [Sources/Suddenly/Assistant.swift](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/Sources/Suddenly/Assistant.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | Commercial access: a separate paid hosted plan is available; building from source remains free. AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [tiagoantunespt](https://github.com/tiagoantunespt). Independently curated. |
| Format | macOS app (Swift) |
| Platform and availability | macOS 14 or later; build from source with Xcode 16 or later. |
| Jev's role | Optional. With the user's TypeSafe key, jev-latest chooses how each script line is delivered, matches pictures to panels and locates named characters in pictures. |
| Requirements | macOS 14 or later; Xcode 16 or later; optional TypeSafe or OpenRouter key. |
| License | [MIT](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/LICENSE) |

## When to use

- You want to make printable or shareable comics from your own pictures.
- You want automatic lettering help while keeping manual control over the page.

## How it works

The user adds pictures and writes a plain-text script. Jev chooses among fixed delivery styles, and the app applies a choice only when confidence is at least 0.55, leaving explicit delivery instructions alone. It also matches pictures to panel descriptions and finds character faces using Jev image support. Undecodable responses raise an error. Layout and picture effects run on the Mac.

## Get started

```sh
git clone https://github.com/tiagoantunespt/suddenly.git
cd suddenly
scripts/build-app.sh
open build/Suddenly.app
```

Add pictures and write a script, for example a line starting with CAT (thinking):. To enable Jev, add a TypeSafe key in Settings.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/README.md)
- Jev integration: [Sources/ComicCore/AI/Director.swift](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/Sources/ComicCore/AI/Director.swift)
- Jev integration: [Sources/Suddenly/Assistant.swift](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/Sources/Suddenly/Assistant.swift)

## Limits and data handling

The author says the Jev and other built-in provider integrations were tested against stand-ins, not the live services. AI features send script text and small copies of pictures directly to the chosen provider. Fonts have a separate SIL Open Font License.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 0136a002a103](https://github.com/tiagoantunespt/suddenly/tree/0136a002a103ec5644f698cb6e9a1a62039edc69). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
