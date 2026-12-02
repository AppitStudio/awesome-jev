# autoground by Nikolas Göbel (informal proof assistant that uses Jev as its proof kernel to check agents' claims about a codebase)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Experimental Rust CLI plus agent skills (`/brief`, `/verify`, `create-grounded-feature-map`, `ground-feature-map`) for keeping explanations of a codebase grounded. You and your agents write briefs in a small language of claims with witnesses (files that back them), and `autoground check` asks Jev to accept or reject each step, so a brief or feature map can be re-verified cheaply after the code changes. The README is candid that a System One kernel is informal and non-deterministic, so it admits both false positives and false negatives. Every command is capped at a 1-cent budget by default.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/comnik/autoground) |
| Maintainer | [Nikolas Göbel (comnik)](https://github.com/comnik) ([@NikolasGoebel](https://x.com/NikolasGoebel) on X). Independently curated. |
| Format | Rust CLI + agent skills (`make install`) |
| Requirements | Rust 1.88+; a TypeSafe API key. |
| License | [MIT](https://github.com/comnik/autoground/blob/63313b2e79978e62318c217c4ad6b373784e012d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/NikolasGoebel/status/2127915225168908537)). |
| Jev evidence | [`src/oracle/jev.rs`](https://github.com/comnik/autoground/blob/63313b2e79978e62318c217c4ad6b373784e012d/src/oracle/jev.rs) at the pinned commit. |

## When to use

- Developers who want agent-written briefs and feature maps that fail loudly when the code drifts.
- Mismatch: formal verification; it is explicitly informal.

## How it works

`src/oracle/jev.rs` posts each claim and its witnesses to `https://api.typesafe.ai/v1/systemone` with `jev-latest` and enforces the default budget cap. Integration evidence: [`src/oracle/jev.rs`](https://github.com/comnik/autoground/blob/63313b2e79978e62318c217c4ad6b373784e012d/src/oracle/jev.rs).

## Get started

Install the binary and skills, then check the README itself.

```sh
git clone https://github.com/comnik/autoground && cd autoground
export TYPESAFE_API_KEY=...
make install
autoground check README.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Grounded feature map skill: [github.com/comnik/autoground/blob/main/skills/create-grounded-feature-map/SKILL.md](https://github.com/comnik/autoground/blob/main/skills/create-grounded-feature-map/SKILL.md)
- Demo video: [www.youtube.com/watch?v=lJeqCtzWWmo](https://www.youtube.com/watch?v=lJeqCtzWWmo)

## Limits and data handling

Claims and witness file contents go to TypeSafe. Early experiment per the README.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 63313b2e7997](https://github.com/comnik/autoground/tree/63313b2e79978e62318c217c4ad6b373784e012d). Inspected the README, LICENSE and `src/oracle/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
