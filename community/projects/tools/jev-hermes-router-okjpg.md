# jev-hermes-router by Bruno Okamoto (Jev picks a light-to-maximum model tier and effort for each Hermes message within your Codex or Claude subscription)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A small Hermes Agent plugin (Portuguese README, v0.3.1) that asks Jev, for every message you type, which of four tiers it needs (light, standard, heavy, maximum) and how much reasoning effort, then maps that to models of your session's provider (Codex via ChatGPT login or Anthropic via Claude login). Follow-ups such as "ok" stay on the model that holds the warm context, risky actions are never downgraded, and any Jev failure falls back to your normal model with the reason shown. It stays within one provider and only works with subscription logins; its goal is to stretch quota, not cut a dollar bill. `/jev relatorio` reports estimated savings.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/okjpg/jev-hermes-router) |
| Maintainer | [Bruno Okamoto (okjpg)](https://github.com/okjpg). Independently curated. |
| Format | Hermes Agent plugin (Python) + skill |
| Requirements | Hermes 0.21.4+ with a ChatGPT or Claude subscription login, and `TYPESAFE_API_KEY` (or `OPENROUTER_API_KEY`) in `~/.hermes/.env`. |
| License | [MIT](https://github.com/okjpg/jev-hermes-router/blob/6742031202f58395bd8b19bd2678581ae93587e2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/okjpg/jev-hermes-router/blob/6742031202f58395bd8b19bd2678581ae93587e2/jev.py) at the pinned commit. |

## When to use

- Hermes users on a ChatGPT or Claude subscription who want simple messages to use a lighter model and save quota.
- Mismatch: API-key or OpenRouter LLM setups (it switches itself off), cross-provider routing, or cron and subagent calls.

## How it works

`jev.py` posts your message (plus, by default, your previous two messages, capped at 2,000 characters) to `https://api.typesafe.ai/v1/systemone` with model `jev-latest`; `policy.py` turns the tier and effort probabilities into the model and effort used by the `pre_llm_call` hook. Integration evidence: [`jev.py`](https://github.com/okjpg/jev-hermes-router/blob/6742031202f58395bd8b19bd2678581ae93587e2/jev.py).

## Get started

Run the install script (or read its 40 lines first), open a new Hermes session and run the setup wizard.

```sh
curl -fsSL https://raw.githubusercontent.com/okjpg/jev-hermes-router/main/install.sh | sh
# then, in a new Hermes session:
/jev setup
/jev relatorio
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (Portuguese): [github.com/okjpg/jev-hermes-router/blob/6742031202f58395bd8b19bd2678581ae93587e2/README.md](https://github.com/okjpg/jev-hermes-router/blob/6742031202f58395bd8b19bd2678581ae93587e2/README.md)
- Install script: [github.com/okjpg/jev-hermes-router/blob/6742031202f58395bd8b19bd2678581ae93587e2/install.sh](https://github.com/okjpg/jev-hermes-router/blob/6742031202f58395bd8b19bd2678581ae93587e2/install.sh)
- Tests: [github.com/okjpg/jev-hermes-router/tree/6742031202f58395bd8b19bd2678581ae93587e2/tests](https://github.com/okjpg/jev-hermes-router/tree/6742031202f58395bd8b19bd2678581ae93587e2/tests)

## Limits and data handling

Your typed text goes to Jev; agent replies and tool results do not. The local log stores only numbers. Savings are not measured externally. Last push 2026-09-27; backlog candidate from 2026-09-27 listed now.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 6742031202f5](https://github.com/okjpg/jev-hermes-router/tree/6742031202f58395bd8b19bd2678581ae93587e2). Inspected the README, LICENSE and `jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
