# effortless-google-bridge by PeterBerthelsen (Hermes companion for effortless-hermes: Gemini thinking-level support plus an OpenRouter fallback for the Jev effort judge)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A companion plugin for the listed effortless-hermes, where Jev picks the reasoning effort for each turn. It maps that choice onto Gemini's `thinkingLevel` in Hermes's Google provider, and if the direct TypeSafe call fails (402, 429 or timeout) it asks Jev again through OpenRouter's Decisions API. effortless-hermes itself is not modified.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/PeterBerthelsen/hermes-effortless-google-bridge) |
| Maintainer | [PeterBerthelsen](https://github.com/PeterBerthelsen). Independently curated. |
| Format | Hermes Agent plugin (Python, standard library only) |
| Requirements | Hermes Agent 0.21.7+ with effortless-hermes installed. `TYPESAFE_API_KEY`; `OPENROUTER_API_KEY` for the fallback. |
| License | [MIT](https://github.com/PeterBerthelsen/hermes-effortless-google-bridge/blob/240c9adf5781a1f637ec99d8bfce7bcd936f4622/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`__init__.py`](https://github.com/PeterBerthelsen/hermes-effortless-google-bridge/blob/240c9adf5781a1f637ec99d8bfce7bcd936f4622/__init__.py) at the pinned commit. |

## When to use

- You use effortless-hermes with Gemini models in Hermes, or want the Jev judge to keep working when your TypeSafe balance runs out.
- Mismatch: users of other providers; it only matters for the Google provider and the effortless-hermes Jev judge.

## How it works

`__init__.py` wraps effortless-hermes's `llm_request` middleware: it turns `thinking_config.thinkingLevel` into a temporary `reasoning_effort` for the Jev judge, strips it again before the Google call, and on a failed TypeSafe call posts the same decision to `openrouter.ai/api/alpha/decisions` with `~typesafe/jev-latest`. Integration evidence: [`__init__.py`](https://github.com/PeterBerthelsen/hermes-effortless-google-bridge/blob/240c9adf5781a1f637ec99d8bfce7bcd936f4622/__init__.py).

## Get started

Install both plugins, add the keys to your Hermes profile `.env`, and enable both in `config.yaml` with `judge_backend: jev`.

```sh
hermes plugins install ivcained/effortless-hermes
hermes plugins install PeterBerthelsen/hermes-effortless-google-bridge
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- effortless-hermes (listed): [github.com/ivcained/effortless-hermes](https://github.com/ivcained/effortless-hermes)
- Tests: [github.com/PeterBerthelsen/hermes-effortless-google-bridge/tree/240c9adf5781a1f637ec99d8bfce7bcd936f4622/tests](https://github.com/PeterBerthelsen/hermes-effortless-google-bridge/tree/240c9adf5781a1f637ec99d8bfce7bcd936f4622/tests)

## Limits and data handling

Each turn's prompt context goes to TypeSafe, and to OpenRouter when the fallback fires; both may charge. New project (created 2026-12-15); behaviour depends on effortless-hermes's middleware contract staying stable.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 240c9adf5781](https://github.com/PeterBerthelsen/hermes-effortless-google-bridge/tree/240c9adf5781a1f637ec99d8bfce7bcd936f4622). Inspected the README, LICENSE status and `__init__.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
