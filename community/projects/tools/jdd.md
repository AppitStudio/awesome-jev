# JDD (Jev Driven Docs)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Semantic unit-testing tool for documentation that uses TypeSafe Jev noul probabilities to check whether AI-generated docs state what they should.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anteloc/jdd) |
| Maintainer | [anteloc](https://github.com/anteloc). Independently curated. |
| Format | Python CLI & agent skill (AGPL-3.0) |
| Requirements | Python 3.13+ with uv, Node.js 22.20+ (for the bundled agent skill), and a TypeSafe API key (`TYPESAFE_API_KEY`). |
| License | [AGPL-3.0](https://github.com/anteloc/jdd/blob/3383312273bb2332203293e02fe4112b3a6ebb29/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jdd/assertions.py`](https://github.com/anteloc/jdd/blob/3383312273bb2332203293e02fe4112b3a6ebb29/src/jdd/assertions.py) at the pinned commit. |

## When to use

- You want coding agents to verify that generated or updated documentation actually satisfies semantic assertions, not just syntax checks.
- You want a minimal TDD-style workflow for docs powered by Jev `noul` probabilities.

## How it works

You declare plain-language assertions about what a document should communicate; `src/jdd/assertions.py` sends the document and assertions to TypeSafe Jev as `noul` yes/no questions and evaluates the returned probabilities against pass thresholds. Integration evidence: [`src/jdd/assertions.py`](https://github.com/anteloc/jdd/blob/3383312273bb2332203293e02fe4112b3a6ebb29/src/jdd/assertions.py).

## Get started

```sh
uv add --dev "jdd @ git+https://github.com/anteloc/jdd"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/anteloc/jdd/blob/3383312273bb2332203293e02fe4112b3a6ebb29/src/jdd/assertions.py](https://github.com/anteloc/jdd/blob/3383312273bb2332203293e02fe4112b3a6ebb29/src/jdd/assertions.py)
- Project README: [github.com/anteloc/jdd/blob/3383312273bb2332203293e02fe4112b3a6ebb29/README.md](https://github.com/anteloc/jdd/blob/3383312273bb2332203293e02fe4112b3a6ebb29/README.md)

## Limits and data handling

Marked as an early proof of concept whose API may change. Documentation text is sent to TypeSafe's API and may incur charges; AGPL-3.0 applies to the repository code (skills/docs include CC-BY-SA-4.0 notice).

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 3383312273bb](https://github.com/anteloc/jdd/tree/3383312273bb2332203293e02fe4112b3a6ebb29). Inspected the upstream README, license file (`AGPL-3.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
