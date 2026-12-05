# agent-decisions by Luke Mauldin (a `decide` CLI that sends an agent's small judgment calls to Jev or other decision models, typed and logged)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Bun/TypeScript command-line tool, `decide`, that lets local agents and skills ask typed questions (predicate, choice, score, compare) and run typed extraction. Each call is routed to the provider and key configured for an organisation: TypeSafe Jev (`jev-1.14.0`), Gemini Decisions, Cloudflare Clef or OpenAI Decisions. It validates requests against each provider's limits and reports answer probabilities without approving any action.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/LukeMauldin/agent-decisions) |
| Maintainer | [Luke Mauldin](https://github.com/LukeMauldin). Independently curated. |
| Format | TypeScript CLI (Bun) |
| Requirements | Bun (version pinned in `mise.toml`), zsh for the install script; a TypeSafe API key for the Jev provider. |
| License | [MIT](https://github.com/LukeMauldin/agent-decisions/blob/78f0024073c82b322b21c3560038ad464e14ebeb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/LukeMauldin/status/2129013780310904885)). |
| Jev evidence | [`src/providers/jev.ts`](https://github.com/LukeMauldin/agent-decisions/blob/78f0024073c82b322b21c3560038ad464e14ebeb/src/providers/jev.ts) at the pinned commit. |

## When to use

- Agent and skill authors who want small yes/no, choice or score calls typed, logged and calibrated instead of buried in a prompt, with one CLI across several decision providers.
- Mismatch: an approval system; it reports probabilities and leaves the action to the caller.

## How it works

`src/providers/jev.ts` posts native requests to `https://api.typesafe.ai/v1/systemone` and checks them against Jev's documented limits; `src/route.ts` picks the provider per organisation from `config.example.toml`. Integration evidence: [`src/providers/jev.ts`](https://github.com/LukeMauldin/agent-decisions/blob/78f0024073c82b322b21c3560038ad464e14ebeb/src/providers/jev.ts).

## Get started

Build and install the binary with Bun, then validate a request offline before a live call.

```sh
git clone https://github.com/LukeMauldin/agent-decisions && cd agent-decisions
bun install && bun run check && bun run build
zsh scripts/install            # installs decide to ~/.local/bin
decide example --type predicate > request.json
decide validate --request request.json --provider jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- CLI contract: [github.com/LukeMauldin/agent-decisions/blob/78f0024073c82b322b21c3560038ad464e14ebeb/docs/interface-v2.md](https://github.com/LukeMauldin/agent-decisions/blob/78f0024073c82b322b21c3560038ad464e14ebeb/docs/interface-v2.md)

## Limits and data handling

Request state goes to the chosen provider. Version 0.4.0, first published 2026-12-05; question sets and calibration suites belong to the calling skill.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 78f0024073c8](https://github.com/LukeMauldin/agent-decisions/tree/78f0024073c82b322b21c3560038ad464e14ebeb). Inspected the README, LICENSE and `src/providers/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
