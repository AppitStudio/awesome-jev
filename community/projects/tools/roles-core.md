# roles-core by cdgriffith10 (agent roles and skill trees for Claude Code, Antigravity and Codex, with a Jev router for ad-hoc prompts)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Modular agent roles (analyst, ml, experimenter, builder, reviewer, scout), epistemic sub-roles and progressive-disclosure skill trees that load `SKILL.md` procedures on demand. Routing has two tiers: deterministic code inside study and build harnesses, and `jev-route`, which asks Jev to pick the role, sub-role and team size when you prompt a general session without naming one.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cdgriffith10/roles-core) |
| Maintainer | [cdgriffith10](https://github.com/cdgriffith10). Independently curated. |
| Format | Markdown roles/skills + Python router script |
| Requirements | Claude Code, Antigravity or Codex; Python 3 and a TypeSafe API key for `jev-route`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`bin/jev-route.py`](https://github.com/cdgriffith10/roles-core/blob/9511cd86a8453f95f99a5ff8a761eba3e382863a/bin/jev-route.py) at the pinned commit. |

## When to use

- Heavy Claude Code or Codex users who keep many specialised roles and want a cheap router to pick one.
- Mismatch: a turnkey agent; this is a personal role library.

## How it works

`bin/jev-route.py` sends the request to `https://api.typesafe.ai/v1/systemone` (`jev-1.14.0`) with Choice questions over the role table and returns the pick with probabilities. Integration evidence: [`bin/jev-route.py`](https://github.com/cdgriffith10/roles-core/blob/9511cd86a8453f95f99a5ff8a761eba3e382863a/bin/jev-route.py).

## Get started

Clone, link the roles and router into your agent config, then route a prompt.

```sh
git clone https://github.com/cdgriffith10/roles-core && cd roles-core
TYPESAFE_API_KEY=... python3 bin/jev-route.py "<request>"
python3 bin/jev-route.py --table   # show the routing table
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Router tests: [github.com/cdgriffith10/roles-core/blob/9511cd86a8453f95f99a5ff8a761eba3e382863a/bin/test_jev_route.py](https://github.com/cdgriffith10/roles-core/blob/9511cd86a8453f95f99a5ff8a761eba3e382863a/bin/test_jev_route.py)

## Limits and data handling

Prompts sent to `jev-route` go to TypeSafe. Some referenced stacks are marked "to be posted soon". No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 9511cd86a845](https://github.com/cdgriffith10/roles-core/tree/9511cd86a8453f95f99a5ff8a761eba3e382863a). Inspected the README, licence status (no licence file) and `bin/jev-route.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
