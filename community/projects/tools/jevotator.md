# jevotator by Colin Fraser (config-based batteries of conditional text-annotation questions, answered by Jev or other annotators, with audits and agreement reports)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A small framework for annotating text at scale. Questions live in a readable Markdown bank (choice, free text or JSON), a YAML battery composes them into a tree where later questions fire only on earlier answers, and runs over CSV or JSON produce flat or nested outputs. A `quote` command estimates cost before a run, answers are cached, and an `audit:` block re-runs a reproducible sample on a second annotator and reports agreement (exact %, Cohen's kappa, confusion matrices). Backends: the OpenRouter Decisions API with a Jev preset, OpenAI-compatible chat, a mock, or your own.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/colin-fraser/jevotator) |
| Maintainer | [Colin Fraser](https://github.com/colin-fraser). Independently curated. |
| Format | Python package and CLI |
| Requirements | Python and an OpenRouter key for the Jev backend (default model `typesafe/jev-1.13`, override with `JEV_MODEL`). Install from source with `pip install -e .`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jevotator/backends/jev.py`](https://github.com/colin-fraser/jevotator/blob/22cb4a3d27d253831cda6b4300f861c81cbcaf58/src/jevotator/backends/jev.py) at the pinned commit. |

## When to use

- Researchers or analysts running branching annotation schemes over many texts, with a second annotator to audit agreement.
- Mismatch: free-form generation tasks only (Jev answers choice questions; text and JSON need a chat model).

## How it works

`src/jevotator/backends/jev.py` is a preset of the Decisions backend in `backends/decisions.py`, which posts `state` and typed questions to `https://openrouter.ai/api/alpha/decisions`; choice questions go to Jev and `[text]` or `[json]` questions need the chat backend. Integration evidence: [`src/jevotator/backends/jev.py`](https://github.com/colin-fraser/jevotator/blob/22cb4a3d27d253831cda6b4300f861c81cbcaf58/src/jevotator/backends/jev.py).

## Get started

Install from source, then validate, quote and run the example battery.

```sh
git clone https://github.com/colin-fraser/jevotator && cd jevotator
pip install -e .
jevotator validate examples/batteries/audit.yaml -i examples/sample.csv
jevotator quote examples/batteries/audit.yaml -i examples/sample.csv
jevotator run examples/batteries/audit.yaml -i examples/sample.csv -j 16 -o out.csv --yes
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example question bank: [github.com/colin-fraser/jevotator/blob/22cb4a3d27d253831cda6b4300f861c81cbcaf58/examples/questions.md](https://github.com/colin-fraser/jevotator/blob/22cb4a3d27d253831cda6b4300f861c81cbcaf58/examples/questions.md)
- Example batteries: [github.com/colin-fraser/jevotator/tree/22cb4a3d27d253831cda6b4300f861c81cbcaf58/examples/batteries](https://github.com/colin-fraser/jevotator/tree/22cb4a3d27d253831cda6b4300f861c81cbcaf58/examples/batteries)
- Changelog: [github.com/colin-fraser/jevotator/blob/22cb4a3d27d253831cda6b4300f861c81cbcaf58/NEWS.md](https://github.com/colin-fraser/jevotator/blob/22cb4a3d27d253831cda6b4300f861c81cbcaf58/NEWS.md)

## Limits and data handling

Annotated texts are sent to OpenRouter. No licence file at the reviewed commit, so it is not open source in the OSI sense; ask the author before reuse. Single public commit (2026-12-10).

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 22cb4a3d27d2](https://github.com/colin-fraser/jevotator/tree/22cb4a3d27d253831cda6b4300f861c81cbcaf58). Inspected the README, the repository root (no licence file) and `src/jevotator/backends/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
