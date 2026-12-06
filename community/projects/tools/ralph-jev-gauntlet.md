# ralph-jev-gauntlet by Flávio Martil (an agent loop where Jev screens each requirement before a blind critic agent decides)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Builds on ralph-jev and adds the Gauntlet Loop pattern: when the builder agent claims it is done, Jev first answers one yes/no question per requirement (taken from a criteria file, the objective's acceptance criteria or checkboxes) plus whether tests actually ran. Only attempts that pass that screen go to a separate critic agent (Claude Code or Codex), which compares the new attempt and the best one so far blind, as A and B in random order, and must pick the new one and pass every requirement. The loop can run until the work wins, bounded by iteration and cost limits.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/flaviomartil/ralph-jev-gauntlet) |
| Maintainer | [Flávio Martil](https://github.com/flaviomartil). Independently curated. |
| Format | Rust CLI + Node.js judge scripts |
| Requirements | Rust (edition 2024), Node.js 18+, git, a builder agent CLI, a critic CLI (`claude` or `codex`), and a TypeSafe API key. |
| License | [MIT](https://github.com/flaviomartil/ralph-jev-gauntlet/blob/def897f6f1528a7db0abc8530b5381c06feb2391/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev/lib/gauntlet.mjs`](https://github.com/flaviomartil/ralph-jev-gauntlet/blob/def897f6f1528a7db0abc8530b5381c06feb2391/jev/lib/gauntlet.mjs) at the pinned commit. |

## When to use

- Long agent runs where self-grading is too lenient and you want a cheap requirement screen before an expensive blind critic.
- Mismatch: quick one-shot tasks; the critic loop adds agent cost and time.

## How it works

`jev/lib/gauntlet.mjs` builds the per-requirement `c1..cN` and `verified` noul questions and sends them through `jev/lib/jev.mjs` to `https://api.typesafe.ai/v1/systemone`; any answer below its threshold rejects the attempt before the critic runs, and if Jev is unreachable the judge goes straight to the critic. Integration evidence: [`jev/lib/gauntlet.mjs`](https://github.com/flaviomartil/ralph-jev-gauntlet/blob/def897f6f1528a7db0abc8530b5381c06feb2391/jev/lib/gauntlet.mjs).

## Get started

Clone and run the installer; it creates a separate user config so it can sit next to ralph-jev.

```sh
git clone https://github.com/flaviomartil/ralph-jev-gauntlet.git && cd ralph-jev-gauntlet
jev/install.sh
export TYPESAFE_API_KEY=...
ralph-jev-gauntlet run -p "...objective with acceptance criteria..."
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Gauntlet gate diagram: [github.com/flaviomartil/ralph-jev-gauntlet/blob/def897f6f1528a7db0abc8530b5381c06feb2391/docs/architecture/gauntlet.png](https://github.com/flaviomartil/ralph-jev-gauntlet/blob/def897f6f1528a7db0abc8530b5381c06feb2391/docs/architecture/gauntlet.png)
- Base project ralph-jev: [github.com/flaviomartil/ralph-jev](https://github.com/flaviomartil/ralph-jev)

## Limits and data handling

Redacted evidence and the requirements go to TypeSafe; the critic CLI bills separately. Thresholds are configurable per requirement.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit def897f6f152](https://github.com/flaviomartil/ralph-jev-gauntlet/tree/def897f6f1528a7db0abc8530b5381c06feb2391). Inspected the README, LICENSE and `jev/lib/gauntlet.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
