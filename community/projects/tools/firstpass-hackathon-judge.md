# First Pass by Boluwatife Olusi (first-pass reviewer for hackathon entries on Fly.io Sprites: reads repos without running them and scores the rules with Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Agent that lives on a Fly.io Sprite, finds submissions on its own (GitHub, the Fly forum, Bluesky), reads each repo's code in memory without running it, and checks it against a written rulebook. Jev answers small factual questions about the evidence (does it run on a timer, call the connector gateway, do real work when triggered) and code combines them; anything below 80% confidence either way goes to a human judge with the exact reason. Judges get a per-entry dossier in Box, a daily digest and emailed answers. It was run on Hacksgiving 2026 (330+ entries) and once on a different rulebook; it never contacts entrants or ranks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/GrimTech/firstpass) |
| Maintainer | [Boluwatife Olusi](https://github.com/GrimTech). Independently curated. |
| Format | Python 3 (standard library) agent and web server for Fly.io Sprites |
| Requirements | Python 3; for live use a Fly.io Sprite with Sprites connectors (TypeSafe, OpenRouter, Box, Pinecone, AgentMail). The demo runs offline. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`firstpass/clients.py`](https://github.com/GrimTech/firstpass/blob/242fe33fce2656b227a45ee150a337018d247029/firstpass/clients.py) at the pinned commit. |

## When to use

- Organisers of hackathons, challenges or app-store-style reviews with written rules who want clear cases settled and judgement calls routed to people.
- Mismatch: ranking or picking winners; it deliberately does neither.

## How it works

`firstpass/clients.py` has a `JevClient` that calls System One with `jev-latest` through the Sprites gateway, falling back to Jev through OpenRouter when TypeSafe fails or returns an incomplete answer. Integration evidence: [`firstpass/clients.py`](https://github.com/GrimTech/firstpass/blob/242fe33fce2656b227a45ee150a337018d247029/firstpass/clients.py).

## Get started

Run the offline demo first; deploying to a Sprite needs the connectors set up as in the README.

```sh
git clone https://github.com/GrimTech/firstpass && cd firstpass
python -m firstpass demo            # invented hackathon, end to end, no accounts
python -W ignore -m unittest discover -s tests
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/GrimTech/firstpass/blob/main/HOW-IT-WORKS.md](https://github.com/GrimTech/firstpass/blob/main/HOW-IT-WORKS.md)

## Limits and data handling

Entry READMEs, posts and code excerpts are sent to TypeSafe, OpenRouter and Pinecone; dossiers go to your Box folder. Hackathon-specific defaults. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 242fe33fce26](https://github.com/GrimTech/firstpass/tree/242fe33fce2656b227a45ee150a337018d247029). Inspected the README, licence status (no licence file) and `firstpass/clients.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
