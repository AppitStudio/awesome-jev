# typed-decision-spec (TDS) by Patryk Orwat (a machine-checked Lean 4 contract for typed decision engines, with Jev as a reference engine)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Lean 4 specification (core Lean only) of what a typed decision engine promises: answers bound to the declared options, normalised probabilities, confidence gating and deferral, and loop semantics for System 1.5 engines. Golden vectors are derived from the spec, and a differential conformance suite checks real engines against them; the committed reports include captures and calibration runs against Jev 1.14 alongside the author's own basal engine and other models.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/patrykorwat/typed-decision-spec) |
| Maintainer | [Patryk Orwat (patrykorwat)](https://github.com/patrykorwat). Independently curated. |
| Format | Lean 4 proofs + Python conformance suite |
| Requirements | Lean 4 (v4.36.0 toolchain, via elan/lake) and Python 3; a TypeSafe API key only to capture new Jev runs. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/PatrykOrwat/status/2128776090642420043)). |
| Jev evidence | [`conformance/capture/capture.py`](https://github.com/patrykorwat/typed-decision-spec/blob/806353c7f7e0decb065e0c9574ea2b28cb4c263d/conformance/capture/capture.py) at the pinned commit. |

## When to use

- Engineers who want a precise, checkable definition of what a Jev-style decision API should return, or a conformance harness for comparing engines.
- Mismatch: an accuracy leaderboard; accuracy and calibration are reported in prose, not proved.

## How it works

`conformance/capture/capture.py` has a Jev driver that sends test cases to `https://api.typesafe.ai/v1/systemone` (pinned `jev-1.14.0`) and records responses for the conformance suite; reports live in `docs/reports/` (for example `r1-jev-2026-11-29`). Integration evidence: [`conformance/capture/capture.py`](https://github.com/patrykorwat/typed-decision-spec/blob/806353c7f7e0decb065e0c9574ea2b28cb4c263d/conformance/capture/capture.py).

## Get started

Build the proofs and run the conformance suite offline; capturing new engine runs needs keys.

```sh
git clone https://github.com/patrykorwat/typed-decision-spec && cd typed-decision-spec
lake build                                # the proofs
python3 conformance/conformance.py        # conformance tests incl. the Lean export
python3 conformance/conformance.py --fast # skip the Lean exports
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev capture report: [github.com/patrykorwat/typed-decision-spec/tree/main/docs/reports/r1-jev-2026-11-29](https://github.com/patrykorwat/typed-decision-spec/tree/main/docs/reports/r1-jev-2026-11-29)

## Limits and data handling

Captures send test cases to TypeSafe and other providers. Reports are the author's own runs; the README is long and changes often. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 806353c7f7e0](https://github.com/patrykorwat/typed-decision-spec/tree/806353c7f7e0decb065e0c9574ea2b28cb4c263d). Inspected the README, licence status (no licence file) and `conformance/capture/capture.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
