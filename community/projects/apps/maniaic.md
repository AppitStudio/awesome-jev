# MANIAIC

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Free AI video editor for Mac that cuts footage from instructions, drawings or the timeline; with your own TypeSafe Jev key it finds remarks to the crew, tangents and repeated takes, searches by meaning, and helps pick shorts and place B-roll.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/thejasrao262003/maniaic) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [github.com/thejasrao262003/maniaic](https://github.com/thejasrao262003/maniaic) — source repository; run from source. |
| Pricing and access | Free download and source build (MIT). Jev features are optional and need your own TypeSafe key; Claude features are optional. Checked 2026-12-28. |
| Jev evidence | [Sources/ManiaicCore/Jev.swift](https://github.com/thejasrao262003/maniaic/blob/d0dad5ad1a17e0a18e2fcbe28b3fc99a72ef58ea/Sources/ManiaicCore/Jev.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [thejasrao262003](https://github.com/thejasrao262003). Independently curated. |
| Format | Native macOS app (Swift), MIT |
| Platform and availability | macOS 26 or later; native Swift app with downloadable releases and 69 MCP tools. |
| Jev's role | Optional. Sources/ManiaicCore/Jev.swift asks Jev (model jev-1.16.0) small questions about transcript lines and returns probabilities; MANIAIC uses them to clean up the script, search by meaning, pick shorts and place B-roll. Without a key, or when Jev cannot be reached, its own rules do the job. |
| Requirements | macOS 26+; a TypeSafe API key for the optional Jev features. |
| License | [MIT](https://github.com/thejasrao262003/maniaic/blob/d0dad5ad1a17e0a18e2fcbe28b3fc99a72ef58ea/LICENSE) |

## When to use

- You edit talking-head or vlog footage on a Mac and want help removing off-script remarks and repeated takes.
- You want meaning-based search across a transcript.

## How it works

Transcribing, cutting and exporting happen on the Mac. When Jev is on, transcript lines are sent as questions and the returned probabilities decide which lines are remarks to the crew, tangents or repeated takes; every removed line says why.

## Get started

Download the latest release from GitHub, or build from source as described in the README. Add a key in Settings → Jev. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/thejasrao262003/maniaic/blob/d0dad5ad1a17e0a18e2fcbe28b3fc99a72ef58ea/README.md)
- Jev integration: [Sources/ManiaicCore/Jev.swift](https://github.com/thejasrao262003/maniaic/blob/d0dad5ad1a17e0a18e2fcbe28b3fc99a72ef58ea/Sources/ManiaicCore/Jev.swift)

## Limits and data handling

Jev is off until you add a key. While it is on, transcripts, file names and names of things seen in the footage go to TypeSafe, and calls may incur charges. The README says Jev's judgments were checked on two short made-up scripts and one recording, all in English.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit d0dad5ad1a17](https://github.com/thejasrao262003/maniaic/tree/d0dad5ad1a17e0a18e2fcbe28b3fc99a72ef58ea). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
