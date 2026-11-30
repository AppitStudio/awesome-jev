# JEV × Codex approval preflight by CompleteTech LLC AI Research (experimental reference: Jev answers narrow typed questions before Codex's Guardian review)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Experimental reference implementation (v0.1.0) of an approval preflight for Codex: eligible actions get narrow typed Jev judgments, ordinary code combines them with policy pins and host guards, and ineligible, uncertain or failed cases defer to the existing Guardian review; Codex keeps permission enforcement and execution. Python contract tests and a scripted 24-case replay run offline. The README states the native Codex adapter has not been compiled or run inside Codex and no live TypeSafe evaluation or speed measurement has been done.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/CompleteTech-LLC-AI-Research/jev-codex-approval) |
| Maintainer | [CompleteTech LLC AI Research](https://github.com/CompleteTech-LLC-AI-Research). Independently curated. |
| Format | Python 3.11+ reference implementation (standard library) with a Rust adapter sketch |
| Requirements | Python 3.11+; a TypeSafe API key only for live use. |
| License | [MIT](https://github.com/CompleteTech-LLC-AI-Research/jev-codex-approval/blob/4631d22ad1786140ba2f0dc38b38fe94fd7fad91/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_approval/provider.py`](https://github.com/CompleteTech-LLC-AI-Research/jev-codex-approval/blob/4631d22ad1786140ba2f0dc38b38fe94fd7fad91/jev_approval/provider.py) at the pinned commit. |

## When to use

- People exploring fast typed preflights in front of a coding agent's approval reviewer.
- Mismatch: production use; it is unvalidated against live Codex and live Jev.

## How it works

`jev_approval/provider.py` defines a `SystemOneProvider` posting questions to `https://api.typesafe.ai/v1/systemone`; the replay uses scripted fixtures. Integration evidence: [`jev_approval/provider.py`](https://github.com/CompleteTech-LLC-AI-Research/jev-codex-approval/blob/4631d22ad1786140ba2f0dc38b38fe94fd7fad91/jev_approval/provider.py).

## Get started

Run the offline checks from the source tree; no install needed.

```sh
git clone https://github.com/CompleteTech-LLC-AI-Research/jev-codex-approval.git && cd jev-codex-approval
python -m unittest discover -s tests -t . -v
python benchmarks/run.py   # scripted fixtures, not live Jev
python -m jev_approval questions
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Validation status: [github.com/CompleteTech-LLC-AI-Research/jev-codex-approval/blob/main/STATUS.md](https://github.com/CompleteTech-LLC-AI-Research/jev-codex-approval/blob/main/STATUS.md)

## Limits and data handling

Live mode sends action context to TypeSafe. Experimental; replay results do not measure semantic accuracy.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 4631d22ad178](https://github.com/CompleteTech-LLC-AI-Research/jev-codex-approval/tree/4631d22ad1786140ba2f0dc38b38fe94fd7fad91). Inspected the README, LICENSE and `jev_approval/provider.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
