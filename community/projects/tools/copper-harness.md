# copper-harness

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Rust harness of harnesses that sends one-shot prompts to CLI coding agents or direct APIs, with TypeSafe Jev optionally routing to a harness and scoring the result; CLI, terminal UI and API server with a Vue dashboard.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/CopperConsulting/copper-harness) |
| Maintainer | [CopperConsulting](https://github.com/CopperConsulting). Independently curated. |
| Format | Rust CLI, TUI and server with web dashboard (no LICENSE file) |
| Requirements | Rust toolchain; installed agent CLIs; optional TYPESAFE_API_KEY for Jev routing and scoring. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [crates/core/src/jev.rs](https://github.com/CopperConsulting/copper-harness/blob/bf12a4becae18052476c87533bb0f86a4c2c1009/crates/core/src/jev.rs) at the pinned commit. |

## When to use

- You want one interface over several coding-agent CLIs.
- You want Jev to route prompts to a harness and score results.

## How it works

Jev answers a choice question to pick a harness for a prompt and later scores the result JSON via POST `https://api.typesafe.ai/v1/systemone`. When Jev is unavailable, callers proceed without it; Jev never approves critical actions. Integration evidence: [crates/core/src/jev.rs](https://github.com/CopperConsulting/copper-harness/blob/bf12a4becae18052476c87533bb0f86a4c2c1009/crates/core/src/jev.rs) at the pinned commit.

## Get started

See the [README](https://github.com/CopperConsulting/copper-harness#readme) for build and configuration. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/CopperConsulting/copper-harness/blob/bf12a4becae18052476c87533bb0f86a4c2c1009/README.md)
- Jev integration: [crates/core/src/jev.rs](https://github.com/CopperConsulting/copper-harness/blob/bf12a4becae18052476c87533bb0f86a4c2c1009/crates/core/src/jev.rs)

## Limits and data handling

No LICENSE file, so reuse terms are unverified. Prompts and results may be sent to TypeSafe when Jev is used, and to the chosen agent or API. Built by Copper Consulting Agency.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit bf12a4becae1](https://github.com/CopperConsulting/copper-harness/tree/bf12a4becae18052476c87533bb0f86a4c2c1009). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
