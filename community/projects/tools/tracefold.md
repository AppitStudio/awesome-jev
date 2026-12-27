# Tracefold

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Tool that turns successful AI-agent execution traces into searchable saved programs for later runs, with optional TypeSafe Jev decisions between reads when a compiled step needs judgment.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/moazzam-qureshi/tracefold) |
| Maintainer | [moazzam-qureshi](https://github.com/moazzam-qureshi). Independently curated. |
| Format | Agent tooling with a local LanceDB registry (MIT) |
| Requirements | See the README for runtime requirements; live compilation and optional Jev decisions need provider keys. |
| License | [MIT](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [tracefold/jev.py](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/tracefold/jev.py), [tracefold/jev_choice.py](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/tracefold/jev_choice.py) at the pinned commit. |

## When to use

- You want agents to reuse procedures they already worked out.
- You want compiled agent procedures that can defer judgment to Jev.

## How it works

Code handles predictable steps such as passing values and selecting fields. Where a step needs judgment, a program can ask Jev to choose from a fixed set of labels or defer, and the agent handles what is deferred. Integration evidence: [tracefold/jev.py](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/tracefold/jev.py), [tracefold/jev_choice.py](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/tracefold/jev_choice.py) at the pinned commit.

## Get started

See the README and examples/relay for setup and the Jev decision example. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/README.md)
- examples/relay/README.md: [examples/relay/README.md](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/examples/relay/README.md)
- Jev integration: [tracefold/jev.py](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/tracefold/jev.py)
- Jev integration: [tracefold/jev_choice.py](https://github.com/moazzam-qureshi/tracefold/blob/687b015e19c51f2a033e3bcf27db15b8785b968f/tracefold/jev_choice.py)

## Limits and data handling

Jev decisions are optional. Live compilation and Jev decisions can send data to external providers and incur charges.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 687b015e19c5](https://github.com/moazzam-qureshi/tracefold/tree/687b015e19c51f2a033e3bcf27db15b8785b968f). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
