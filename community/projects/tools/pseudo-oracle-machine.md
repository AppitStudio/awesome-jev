# pseudo-oracle-machine

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Bounded delegation reference architecture and agent skill combining deterministic C0 procedures with TypeSafe Jev (`jev-1.14.0`) C0–C3 routing and explicit abstention.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/amphibians-o/pseudo-oracle-machine) |
| Maintainer | [amphibians-o](https://github.com/amphibians-o). Independently curated. |
| Format | Python package, benchmark harness, and `SKILL.md` (Python, MIT) |
| Requirements | Python and `TYPESAFE_API_KEY` for live Jev routing. |
| License | [MIT](https://github.com/amphibians-o/pseudo-oracle-machine/blob/534e9defdcff90d1c3885d7ac2f7f2111d4b1702/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`pom/jev.py`](https://github.com/amphibians-o/pseudo-oracle-machine/blob/534e9defdcff90d1c3885d7ac2f7f2111d4b1702/pom/jev.py) at the pinned commit. |

## When to use

- Routing exact tasks to deterministic code while using Jev's typed vocabulary to abstain on out-of-bounds or undecidable prompts.
- Studying bounded delegation and prompt-injection resistance on a reproducible closed-world router.

## How it works

`pom/jev.py` calls `https://api.typesafe.ai/v1/systemone` (`DEFAULT_MODEL = "jev-1.14.0"`, `TYPESAFE_API_KEY`) to classify tasks into C0–C3 classes inside a frozen vocabulary. Deterministic code handles C0 number-theory operations while out-of-scope tasks abstain instead of letting a generative model guess. Integration evidence: [`pom/jev.py`](https://github.com/amphibians-o/pseudo-oracle-machine/blob/534e9defdcff90d1c3885d7ac2f7f2111d4b1702/pom/jev.py).

## Get started

Clone the repository, inspect `README.md` and `SKILL.md`, and set `TYPESAFE_API_KEY` before running live router calls.

```sh
git clone https://github.com/amphibians-o/pseudo-oracle-machine.git
cd pseudo-oracle-machine
export TYPESAFE_API_KEY="your-key"
python3 -m pom.bench --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/amphibians-o/pseudo-oracle-machine/blob/534e9defdcff90d1c3885d7ac2f7f2111d4b1702/README.md](https://github.com/amphibians-o/pseudo-oracle-machine/blob/534e9defdcff90d1c3885d7ac2f7f2111d4b1702/README.md)
- Jev client module: [github.com/amphibians-o/pseudo-oracle-machine/blob/534e9defdcff90d1c3885d7ac2f7f2111d4b1702/pom/jev.py](https://github.com/amphibians-o/pseudo-oracle-machine/blob/534e9defdcff90d1c3885d7ac2f7f2111d4b1702/pom/jev.py)

## Limits and data handling

Reference build scope is intentionally narrow: C0 covers eight number-theory operations plus C3 abstention, and C1/C2 handlers return `ABSTAIN_NO_HANDLER`. Benchmark numbers in the README are author-reported and were not independently rerun.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 534e9defdcff](https://github.com/amphibians-o/pseudo-oracle-machine/tree/534e9defdcff90d1c3885d7ac2f7f2111d4b1702). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
