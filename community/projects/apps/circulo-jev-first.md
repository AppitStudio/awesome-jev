# Círculo by cmatosengenharia (a self-evolving "Jev First" agent loop in Portuguese that turns requests into missions, with Jev deciding every step before an LLM runs)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

A Portuguese-language, always-on local system that takes any request (its first domain is family finance tracking), turns it into a mission, researches, builds, measures and keeps improving it and itself. Every decision goes through a cost cascade, rule or cache, then Jev, then a small LLM, then a large one: Jev picks the step and model, decides whether spending is worth it and checks LLM output for format, injection, personal data and fit before it moves on. Missions have hidden acceptance criteria, a ratchet that discards worse versions, and lessons held in quarantine; a local panel runs at 127.0.0.1:8765. With GitHub and Claude Code configured, a Developer agent opens PRs against the loop's own code and a merge gate can merge them automatically.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cmatosengenharia/circulo) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/cmatosengenharia/circulo#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. You supply your own TypeSafe key (and optionally Anthropic, GitHub and Claude Code); usage is billed to your accounts. Without a TypeSafe key a local decider with the same contract stands in. Checked 2026-12-08. |
| Jev evidence | [`circulo/decision.py`](https://github.com/cmatosengenharia/circulo/blob/b66aeb1a8135a79d4a84e2dbaa9dadcf1dd64ad2/circulo/decision.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [cmatosengenharia](https://github.com/cmatosengenharia). Independently curated. |
| Format | Python package, CLI and local web panel |
| Platform and availability | macOS or Linux daemon (launchd or systemd) with a local web panel. |
| Jev's role | First rung of every decision: chooses the cascade step, model and budget use, and checks LLM outputs before they are accepted. |
| Requirements | Python 3 with `pip install -e ".[llm]"`, a TypeSafe API key for real Jev, and optionally an Anthropic key, Claude Code and a GitHub token for building and self-modification. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Portuguese-speaking tinkerers curious about a Jev-first cost cascade in front of LLM agents.
- Mismatch: anyone who wants a finished finance app, or doesn't want an agent that can merge PRs to its own code.

## How it works

`circulo/decision.py` posts to `https://api.typesafe.ai/v1/systemone` with `JEV_MODEL` (default `jev-latest`, falling back to the alias if a pinned version is retired); the cascade and mission code call it before any LLM. Integration evidence: [`circulo/decision.py`](https://github.com/cmatosengenharia/circulo/blob/b66aeb1a8135a79d4a84e2dbaa9dadcf1dd64ad2/circulo/decision.py).

## Get started

Clone, install, configure keys, check the setup, then run it as a service with the panel.

```sh
git clone https://github.com/cmatosengenharia/circulo ~/Projects/circulo && cd ~/Projects/circulo
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[llm]"
circulo configurar     # writes ~/.config/circulo/env
circulo diagnostico
circulo demo           # simulated LLM, no keys
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Install guide: [github.com/cmatosengenharia/circulo/blob/b66aeb1a8135a79d4a84e2dbaa9dadcf1dd64ad2/docs/instalacao.md](https://github.com/cmatosengenharia/circulo/blob/b66aeb1a8135a79d4a84e2dbaa9dadcf1dd64ad2/docs/instalacao.md)
- Design notes: [github.com/cmatosengenharia/circulo/blob/b66aeb1a8135a79d4a84e2dbaa9dadcf1dd64ad2/circulo/DESIGN.md](https://github.com/cmatosengenharia/circulo/blob/b66aeb1a8135a79d4a84e2dbaa9dadcf1dd64ad2/circulo/DESIGN.md)

## Limits and data handling

Requests, mission data (including family finance entries) and LLM outputs go to TypeSafe, and to Anthropic when building is enabled. With a GitHub token and Claude Code configured, agent-written PRs can be merged automatically; review the guardrails section before enabling it. Docs are in Portuguese. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit b66aeb1a8135](https://github.com/cmatosengenharia/circulo/tree/b66aeb1a8135a79d4a84e2dbaa9dadcf1dd64ad2). Inspected the README, the repository root (no licence file) and `circulo/decision.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
