# Jobbuffet

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted job-search portal that ranks roles, tailors resumes and tracks applications; optional TypeSafe Jev makes yes/no and score decisions such as a fit pre-screen over live roles, a typed read of recruiter messages and a second opinion on scam signals.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nitinnat/jobbuffet) |
| Tags | `Open source` · `Free source build` |
| Product homepage | [github.com/nitinnat/jobbuffet](https://github.com/nitinnat/jobbuffet) — source repository; run from source. |
| Pricing and access | Free and self-hosted (Apache-2.0). AI features are optional and need your own Codex/Claude access or TypeSafe key. Checked 2026-12-27. |
| Jev evidence | [backend/jev_client.py](https://github.com/nitinnat/jobbuffet/blob/222d3ef8f2438aef6af1c8f4ed813228229e595f/backend/jev_client.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [nitinnat](https://github.com/nitinnat). Independently curated. |
| Format | Self-hosted web app (Docker) |
| Platform and availability | Self-hosted web app via Docker Compose; install scripts for macOS/Linux and Windows. |
| Jev's role | With a TypeSafe key, Jev pre-screens live roles for fit so the generative read (Codex or Claude) skips sure misses, reads recruiter messages into typed fields, and gives a second opinion on scam signals. AI features are optional. |
| Requirements | Docker; optional TYPESAFE_API_KEY and Codex CLI sign-in or Claude API key. |
| License | [Apache-2.0](https://github.com/nitinnat/jobbuffet/blob/222d3ef8f2438aef6af1c8f4ed813228229e595f/LICENSE) |

## When to use

- You want a private job search that ranks roles and tracks applications locally.
- You want cheap typed pre-screening before more expensive generative reads.

## How it works

Hourly scans collect roles; filters and ranking run locally, and optional Jev calls to `https://api.typesafe.ai` add typed fit, message and scam judgments.

## Get started

```sh
curl -fsSL https://github.com/nitinnat/jobbuffet/releases/latest/download/install.sh | sh
```

The README notes the download (0.3.0) is behind the code on main. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/nitinnat/jobbuffet/blob/222d3ef8f2438aef6af1c8f4ed813228229e595f/README.md)
- Jev integration: [backend/jev_client.py](https://github.com/nitinnat/jobbuffet/blob/222d3ef8f2438aef6af1c8f4ed813228229e595f/backend/jev_client.py)

## Limits and data handling

With Jev enabled, role, profile and message text go to TypeSafe, and calls may incur charges. It never applies for you.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 222d3ef8f243](https://github.com/nitinnat/jobbuffet/tree/222d3ef8f2438aef6af1c8f4ed813228229e595f). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
