# jev-code-reviewer by Tiago Santos (two-stage code review: Jev flags risky files, a cheap coder model reviews only those)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A CLI and agent skill that splits code review across two models: Jev scans every file and flags the risky ones, and only flagged files go to a cheap coder model (Qwen 2.5 Coder) for the actual review. The summary reports files scanned, files flagged, approximate tokens saved, and the Jev and review costs. Both models go through OpenRouter with one key. (Not the same project as egma-ai's jev-code-reviewer.)

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/TiagoSantos16/jev-code-reviewer) |
| Maintainer | [Tiago Santos (TiagoSantos16)](https://github.com/TiagoSantos16). Independently curated. |
| Format | Python CLI (`jev-review`) and agent skill |
| Requirements | Python and an OpenRouter API key (`jev-review auth sk-or-...`). |
| License | [MIT](https://github.com/TiagoSantos16/jev-code-reviewer/blob/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_reviewer/jev_client.py`](https://github.com/TiagoSantos16/jev-code-reviewer/blob/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/src/jev_reviewer/jev_client.py) at the pinned commit. |

## When to use

- Cheap first-pass review on large changes, where most files are fine and only a few deserve a model's attention.
- Mismatch: code that cannot leave the machine, or replacing a careful human review.

## How it works

`src/jev_reviewer/jev_client.py` sends each file with compiled Jev questions to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`, model `typesafe/jev-1.13` by default in `config.py`); flagged files are passed to `reviewer_client.py`. Integration evidence: [`src/jev_reviewer/jev_client.py`](https://github.com/TiagoSantos16/jev-code-reviewer/blob/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/src/jev_reviewer/jev_client.py).

## Get started

Install from GitHub, store your OpenRouter key, check health, then review a directory.

```sh
pip install git+https://github.com/TiagoSantos16/jev-code-reviewer.git
jev-review auth sk-or-...
jev-review --health
jev-review .
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (install, key, usage, agent skill): [github.com/TiagoSantos16/jev-code-reviewer/blob/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/README.md](https://github.com/TiagoSantos16/jev-code-reviewer/blob/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/README.md)
- Config and defaults: [github.com/TiagoSantos16/jev-code-reviewer/blob/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/src/jev_reviewer/config.py](https://github.com/TiagoSantos16/jev-code-reviewer/blob/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/src/jev_reviewer/config.py)
- Tests: [github.com/TiagoSantos16/jev-code-reviewer/tree/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/tests](https://github.com/TiagoSantos16/jev-code-reviewer/tree/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c/tests)

## Limits and data handling

File contents go to OpenRouter and the routed providers. The roughly 90% skip rate and cost savings in the README are the maintainer's. Not on PyPI on the review date (install from GitHub).

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit c2f36b3cf8d4](https://github.com/TiagoSantos16/jev-code-reviewer/tree/c2f36b3cf8d43f14d23f1ee9f0a43056e64cd24c). Inspected the README, LICENSE and `src/jev_reviewer/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
