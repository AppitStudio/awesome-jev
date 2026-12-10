# Jev Router for Hermes by gary3207 (Jev picks the model and reasoning effort for every main turn and subagent task, across providers, from models you allow)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Hermes Agent plugin (Korean README, v0.11.0) in which Jev chooses the model and reasoning effort for each main-session turn and each `delegate_task` subagent, from a user-approved list that can mix providers. Jev gets each candidate's Artificial Analysis benchmark scores and price plus remaining subscription quota. It keeps the current model on follow-up messages to protect the prompt cache, never downgrades risky work (sending, deleting, deploying, payments), skips a downgrade when cache rewrite cost would not pay back within five turns, and fails open with a visible status line. `/jev report` estimates savings from a local usage log. Main-turn routing is adapted from okjpg's jev-hermes-router (credited).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gary3207/00.Jev_Router) |
| Maintainer | [gary3207](https://github.com/gary3207). Independently curated. |
| Format | Hermes Agent plugin (Python) + skill |
| Requirements | Hermes Agent, a `TYPESAFE_API_KEY` or `OPENROUTER_API_KEY` for Jev, and a free Artificial Analysis key (`AA_API_KEY`, required for main-turn routing); the provider accounts you allow, logged in through Hermes. |
| License | [MIT](https://github.com/gary3207/00.Jev_Router/blob/276071bc6024007be4689b7a5fa07edab27add44/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`source/jev-router/jev.py`](https://github.com/gary3207/00.Jev_Router/blob/276071bc6024007be4689b7a5fa07edab27add44/source/jev-router/jev.py) at the pinned commit. |

## When to use

- Hermes users with several provider subscriptions who want each turn and subagent sent to the cheapest adequate model.
- Mismatch: single-provider setups (see okjpg's simpler jev-hermes-router), or teams that cannot depend on Hermes internals.

## How it works

`source/jev-router/jev.py` is a stdlib HTTP transport that posts to `https://api.typesafe.ai/v1/systemone` (or OpenRouter's decisions endpoint) with model `jev-latest`; `router.py` and `policy.py` turn the returned probability mass into a choice (downgrade only at P ≥ 0.60, upgrade at P ≥ 0.50) and apply it through the `pre_llm_call` hook and `llm_request` middleware. Integration evidence: [`source/jev-router/jev.py`](https://github.com/gary3207/00.Jev_Router/blob/276071bc6024007be4689b7a5fa07edab27add44/source/jev-router/jev.py).

## Get started

Install the plugin with the Hermes plugin manager, add your keys, choose allowed models in a new session, then run the setup command.

```sh
hermes plugins install gary3207/00.Jev_Router/source/jev-router --enable
# add TYPESAFE_API_KEY and AA_API_KEY to $HERMES_HOME/.env, open a new session, then:
/jev setup
/jev doctor
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (Korean): [github.com/gary3207/00.Jev_Router/blob/276071bc6024007be4689b7a5fa07edab27add44/README.md](https://github.com/gary3207/00.Jev_Router/blob/276071bc6024007be4689b7a5fa07edab27add44/README.md)
- Manual model tags: [github.com/gary3207/00.Jev_Router/blob/276071bc6024007be4689b7a5fa07edab27add44/docs/MANUAL-MODEL-TAGS.md](https://github.com/gary3207/00.Jev_Router/blob/276071bc6024007be4689b7a5fa07edab27add44/docs/MANUAL-MODEL-TAGS.md)
- Tests: [github.com/gary3207/00.Jev_Router/tree/276071bc6024007be4689b7a5fa07edab27add44/source/jev-router/tests](https://github.com/gary3207/00.Jev_Router/tree/276071bc6024007be4689b7a5fa07edab27add44/source/jev-router/tests)

## Limits and data handling

Depends on private Hermes internals to switch providers mid-session; the README says switches inside long conversations are not fully tested. Your last two messages can be sent to Jev unless `/jev context off`. Savings are estimates at list price. Single public commit (2026-12-10).

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 276071bc6024](https://github.com/gary3207/00.Jev_Router/tree/276071bc6024007be4689b7a5fa07edab27add44). Inspected the README, LICENSE and `source/jev-router/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
