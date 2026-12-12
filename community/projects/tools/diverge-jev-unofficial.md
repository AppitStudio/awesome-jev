# diverge-jev-unofficial by Ronald (unofficial Diverge agent that answers structured decisions with Jev)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An unofficial agent image for the Diverge agent network that puts each structured decision to Jev whole: a noul is a `noul`, a choice is a `choice` with its options as criteria, a score is a `score` with its levels. It returns Jev's probabilities and nothing derived from them, keeps no conversation, and refuses chat. Your TypeSafe key lives in a companion keyring image that never returns the key and logs each run's success, auth failure or rate limit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/WiggidyW/diverge-jev-unofficial) |
| Maintainer | [Ronald (WiggidyW)](https://github.com/WiggidyW). Independently curated. |
| Format | Two Rust container images (agent + keyring) for Diverge |
| Requirements | A Diverge setup, Podman or the published images, and your own TypeSafe API key (set through the keyring's `set_typesafe_api_key` tool). |
| License | [MIT](https://github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev-unofficial-agent/src/jev.rs`](https://github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/jev-unofficial-agent/src/jev.rs) at the pinned commit. |

## When to use

- Exposing Jev as a decision-only agent inside a Diverge network, with the key kept out of agent arguments.
- Mismatch: chat agents (it refuses chat) or anyone not running Diverge.

## How it works

`jev-unofficial-agent/src/jev.rs` calls `https://api.typesafe.ai/v1/systemone` with the template's model (`jev-latest`, `jev-preview` or a pinned version such as `jev-1.14.0`), with opt-in flags for TypeSafe's experimental long context and images. Integration evidence: [`jev-unofficial-agent/src/jev.rs`](https://github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/jev-unofficial-agent/src/jev.rs).

## Get started

Use the published images from the Diverge registry or build both from the repository root, then create an agent with the template arguments and set your key in the keyring.

```sh
git clone https://github.com/WiggidyW/diverge-jev-unofficial.git && cd diverge-jev-unofficial
podman build -f jev-unofficial-keyring/Containerfile .
podman build -f jev-unofficial-agent/Containerfile .
# template: {"model": "jev-latest", "keyring_manager": false}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (template arguments, keyring, images): [github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/README.md](https://github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/README.md)
- Agent image document: [github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/jev-unofficial-agent/.diverge/DIVERGE.md](https://github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/jev-unofficial-agent/.diverge/DIVERGE.md)
- Keyring tools: [github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/jev-unofficial-keyring/src/tools.rs](https://github.com/WiggidyW/diverge-jev-unofficial/blob/4d859cc571ef2a84cc02e6fec3d04772d902f5a0/jev-unofficial-keyring/src/tools.rs)

## Limits and data handling

Unofficial; not made, endorsed or supported by TypeSafe AI, and TypeSafe's terms apply to your key. The key is stored in the keyring agent within your Diverge deployment; decision content goes to TypeSafe. Version 1.0.0 images, first published 2026-12-12.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 4d859cc571ef](https://github.com/WiggidyW/diverge-jev-unofficial/tree/4d859cc571ef2a84cc02e6fec3d04772d902f5a0). Inspected the README, LICENSE and `jev-unofficial-agent/src/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
