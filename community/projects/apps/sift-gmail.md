# Sift (Gmail inbox cleaner)

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Desktop app for clearing a busy Gmail inbox from the keyboard; it groups unread mail by sender and can sort messages into categories with Jev, Claude or local Ollama models.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/synmux/sift) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/synmux/sift](https://github.com/synmux/sift) — source repository; run from source. |
| Pricing and access | Free source build (MIT). Jev sorting needs your own TypeSafe key and TypeSafe charges per use; Claude and local Ollama engines are alternatives. Checked 2026-12-26. |
| Jev evidence | [src/sorting/jev.js](https://github.com/synmux/sift/blob/dc7cd0050c06d25a7f10e6a819e872e4588d506a/src/sorting/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [synmux](https://github.com/synmux). Independently curated. |
| Format | Electron desktop app (macOS, Windows, Linux) |
| Platform and availability | macOS, Windows and Linux (Electron). No release download yet; build from source or use CI builds. |
| Jev's role | Optional sorting: when Jev is chosen as the engine, it sorts unread messages into categories from your rules. Archiving, labeling and unsubscribing are done by the app after you confirm. |
| Requirements | Gmail account; for Jev sorting, a TypeSafe API key. Node.js to build from source. |
| License | [MIT](https://github.com/synmux/sift/blob/dc7cd0050c06d25a7f10e6a819e872e4588d506a/LICENSE) |

## When to use

- You want to clear a large Gmail inbox quickly and optionally sort mail with Jev.
- You want a desktop mail tool that talks to Gmail directly without a middle server.

## How it works

Sift loads unread mail from Gmail on your computer and groups it by sender. If you turn on sorting, the chosen engine (Jev, Claude or Ollama) assigns categories, and you review a category before clearing it.

## Get started

Follow the source build instructions or CI builds linked in the [README](https://github.com/synmux/sift#readme). Use **Try a sample inbox** to look around without connecting Gmail. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/synmux/sift/blob/dc7cd0050c06d25a7f10e6a819e872e4588d506a/README.md)
- Jev integration: [src/sorting/jev.js](https://github.com/synmux/sift/blob/dc7cd0050c06d25a7f10e6a819e872e4588d506a/src/sorting/jev.js)

## Limits and data handling

With Jev or Claude sorting, the sender, subject and preview of each unread message are sent to TypeSafe or Anthropic. Sorting is optional; Jev is one of several engines. No signed release yet.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit dc7cd0050c06](https://github.com/synmux/sift/tree/dc7cd0050c06d25a7f10e6a819e872e4588d506a). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
