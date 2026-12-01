# mini by Pawel Huryn (teaching-size coding agent harness of about 1,400 lines of Python; Jev can approve risky actions as the permission judge)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Small coding agent harness written to be read: goal mode, permissions, skills, MCP servers, resumable sessions and Claude's server-side compaction in about 1,400 lines of Python, and it also runs GPT, Grok, DeepSeek, OpenRouter and local Ollama models. Reads and edits inside the project run freely; for risky actions Jev acts as the permission judge, seeing only the user's own recent words and the action, not tool output that files or web pages could steer. It approves what it is sure about and asks you otherwise. The README reports third of nine harnesses on Terminal-Bench 2.1 with Claude Haiku 5.5.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/phuryn/mini-harness) |
| Maintainer | Pawel Huryn ([phuryn](https://github.com/phuryn); [@PawelHuryn](https://x.com/PawelHuryn) on X). Independently curated. |
| Format | Python CLI (installed with uv) |
| Requirements | uv (Python 3.12+); a model provider key; an OpenRouter API key for the Jev judge. |
| License | [MIT](https://github.com/phuryn/mini-harness/blob/ccf380b25b46ce0b39dd4aac52bae7178fb104d5/LICENSE.md) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/PawelHuryn/status/2127728994149683710)). |
| Jev evidence | [`src/mini/loop.py`](https://github.com/phuryn/mini-harness/blob/ccf380b25b46ce0b39dd4aac52bae7178fb104d5/src/mini/loop.py) at the pinned commit. |

## When to use

- Developers who want to learn how an agent harness works, or want a permission judge that tool output cannot steer.
- Mismatch: a full-featured IDE agent; it is deliberately small.

## How it works

`src/mini/loop.py` sends each risky action plus the last user messages to OpenRouter's `/api/v1/systemone` with model `typesafe/jev-1.13`; `--permissions ask|judge|yes` picks who approves. Integration evidence: [`src/mini/loop.py`](https://github.com/phuryn/mini-harness/blob/ccf380b25b46ce0b39dd4aac52bae7178fb104d5/src/mini/loop.py).

## Get started

Install with uv, set your keys, and run in a project.

```sh
uv tool install git+https://github.com/phuryn/mini-harness
export ANTHROPIC_API_KEY=... OPENROUTER_API_KEY=...
mini --permissions judge
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Terminal-Bench results (README): [github.com/phuryn/mini-harness#readme](https://github.com/phuryn/mini-harness#readme)

## Limits and data handling

Risky-action descriptions and recent user messages go to OpenRouter and TypeSafe when the judge is on. Benchmark numbers are the author's own runs.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit ccf380b25b46](https://github.com/phuryn/mini-harness/tree/ccf380b25b46ce0b39dd4aac52bae7178fb104d5). Inspected the README, LICENSE and `src/mini/loop.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
