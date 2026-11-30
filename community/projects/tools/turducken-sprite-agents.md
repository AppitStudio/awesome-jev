# Turducken by manaal28azhar-max (tree search of coding agents, each in its own Fly.io Sprite; Jev rules on whether the winning change is honest)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Give it a repo and a goal and a Thanksgiving family of coding agents works in parallel, each relative in its own Fly.io Sprite: promising branches fork, broken machines are rewound from checkpoints, an adversary attacks everyone's code, and the winning lineage opens a pull request. Judging stacks visible tests, hidden tests copied in only at the end, a benchmark, a tamper seal on protected files, and a Jev ruling with a probability on whether the diff special-cases inputs or weakens tests. The author's two recorded live runs report large speed-ups on toy tasks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/manaal28azhar-max/turducken) |
| Maintainer | [manaal28azhar-max](https://github.com/manaal28azhar-max). Independently curated. |
| Format | Python package and dashboard for Fly.io Sprites |
| Requirements | Python 3; a Sprites token and connectors (Anthropic, Ollama, OpenRouter, TypeSafe, Pinecone, Apify, Box, GitHub). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/manaal_azhar/status/2127317225900294573)). |
| Jev evidence | [`turducken/connectors.py`](https://github.com/manaal28azhar-max/turducken/blob/fd9fb2e32260f2fa3dbfb8a55e3fb3f6a0aaec6f/turducken/connectors.py) at the pinned commit. |

## When to use

- Developers experimenting with parallel agent search and anti-reward-hacking checks on isolated VMs.
- Mismatch: everyday coding help; it spins up many Sprites per task.

## How it works

`turducken/connectors.py` calls TypeSafe's Jev at `https://api.typesafe.ai` as the family judge; `turducken/judge.py` combines its ruling with tests and the tamper check. Integration evidence: [`turducken/connectors.py`](https://github.com/manaal28azhar-max/turducken/blob/fd9fb2e32260f2fa3dbfb8a55e3fb3f6a0aaec6f/turducken/connectors.py).

## Get started

Create a kitchen Sprite, install inside it, then run a dinner.

```sh
sprite create turducken-kitchen && sprite console -s turducken-kitchen
git clone https://github.com/manaal28azhar-max/turducken && cd turducken
bash scripts/kitchen.sh
python3 -m turducken dinner tasks/primes --serve --port 8080 --repo <you>/turducken-playground
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video: [youtu.be/j6dHHceBFvA](https://youtu.be/j6dHHceBFvA)

## Limits and data handling

Code and diffs go to the model providers and TypeSafe; runs create many Sprites and incur their costs. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit fd9fb2e32260](https://github.com/manaal28azhar-max/turducken/tree/fd9fb2e32260f2fa3dbfb8a55e3fb3f6a0aaec6f). Inspected the README, licence status (no licence file) and `turducken/connectors.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
