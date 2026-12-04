# Jev Bash Gate by Zach Walters (Claude Code plugin that classifies every Bash command an agent is about to run, plus a playground)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Two parts sharing one classifier and policy: a small web playground where you type a bash command and see Jev's ALLOW / ASK / BLOCK verdict, probabilities, latency and cost, and `jev-gate`, a Claude Code PreToolUse hook that blocks irreversible commands, asks a human about uncertain ones and fails closed when Jev can't be reached. The plugin is off by default and is turned on per session or per project.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zachary-walters/jev-demo-bash-gate) |
| Maintainer | [Zach Walters (zachary-walters)](https://github.com/zachary-walters). Independently curated. |
| Format | Claude Code plugin (Python hook, stdlib only) + web playground |
| Requirements | Claude Code 2.1.275+; Python 3.11+; a Vercel AI Gateway API key (uv and just for the playground). |
| License | [MIT](https://github.com/zachary-walters/jev-demo-bash-gate/blob/99ba1d3e36d9aa6f38b79c4b1e990f82edbc5afd/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugins/jev-gate/scripts/jev_gate.py`](https://github.com/zachary-walters/jev-demo-bash-gate/blob/99ba1d3e36d9aa6f38b79c4b1e990f82edbc5afd/plugins/jev-gate/scripts/jev_gate.py) at the pinned commit. |

## When to use

- Claude Code users who want a fast second opinion before an agent runs a destructive shell command.
- Mismatch: a sandbox or security boundary; it is a classifier and can be wrong.

## How it works

`plugins/jev-gate/scripts/jev_gate.py` posts the command and working-directory context to `https://ai-gateway.vercel.sh/typesafe/v1/systemone` (model `typesafe-ai/jev`) and maps the answers to ALLOW, ASK or BLOCK with the policy thresholds. Integration evidence: [`plugins/jev-gate/scripts/jev_gate.py`](https://github.com/zachary-walters/jev-demo-bash-gate/blob/99ba1d3e36d9aa6f38b79c4b1e990f82edbc5afd/plugins/jev-gate/scripts/jev_gate.py).

## Get started

Install the plugin from the repo's marketplace and set the Vercel AI Gateway key in the plugin settings.

```sh
claude plugin install jev-gate --marketplace zachary-walters/jev-demo-bash-gate
# then in Claude Code: /plugin configure jev-gate@jev-demo-bash-gate
# playground: cp .env.example .env && just up
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Plugin README: [github.com/zachary-walters/jev-demo-bash-gate/blob/main/plugins/jev-gate/README.md](https://github.com/zachary-walters/jev-demo-bash-gate/blob/main/plugins/jev-gate/README.md)

## Limits and data handling

Each command and its working directory go to Vercel AI Gateway and TypeSafe. Calls are billed per request on your Vercel team.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 99ba1d3e36d9](https://github.com/zachary-walters/jev-demo-bash-gate/tree/99ba1d3e36d9aa6f38b79c4b1e990f82edbc5afd). Inspected the README, LICENSE and `plugins/jev-gate/scripts/jev_gate.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
