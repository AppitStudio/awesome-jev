# jev-router for Hermes Kanban by haebich (Jev picks the route, model family and reasoning level for each Kanban card)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Hermes plugin that asks Jev 1.13 (via OpenRouter) which route (routine to expert) and model family each Kanban card needs before the dispatcher starts a worker; regex stage rules narrow the options, pinned or claimed cards are never changed, and a Jev failure keeps the profile default. Chat turns are only observed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/haebich/Jev-Router) |
| Maintainer | [haebich](https://github.com/haebich). Independently curated. |
| Format | Hermes plugin (Python) |
| Requirements | Hermes 0.22.5 or later and an OpenRouter key in the router profile's `.env`. |
| License | [MIT](https://github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`kanban_router.py`](https://github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/kanban_router.py) at the pinned commit. |

## When to use

- Letting a Hermes installation send routine Kanban cards to cheaper models and hard ones to stronger models, under rules you write per board or stage.
- Mismatch: installations that cannot send card excerpts to OpenRouter, or that rely on Hermes internals staying stable (the plugin imports private Hermes modules).

## How it works

`kanban_router.py` sweeps the selected boards, builds the allowed routes and families from the policy file (`policy.py`, stage rules by card title), and calls `jev_decide` in `shadow.py`, which sends a bounded, redacted excerpt of the card to `typesafe/jev-1.13` through OpenRouter. A low-confidence family answer falls back to `default_family`; results are written as Hermes per-task overrides and only metadata is stored. Integration evidence: [`kanban_router.py`](https://github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/kanban_router.py).

## Get started

Copy the plugin into each routed profile, enable it, add an OpenRouter key, write a policy file from the example and validate it.

```sh
git clone https://github.com/haebich/Jev-Router.git <HERMES_HOME>/plugins/jev-router
hermes -p <profile> plugins enable jev-router
# add OPENROUTER_API_KEY to the router profile's .env, then:
HERMES_SRC=<hermes checkout> <hermes venv>/bin/python validate.py --policy <HERMES_ROOT>/routing/policy.yaml
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Policy reference: [github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/docs/POLICY.md](https://github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/docs/POLICY.md)
- Two-family example policy: [github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/examples/policy.example.yaml](https://github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/examples/policy.example.yaml)
- Jev call and redaction: [github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/shadow.py](https://github.com/haebich/Jev-Router/blob/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647/shadow.py)

## Limits and data handling

Card titles and a redacted body excerpt go to OpenRouter and TypeSafe; chat turns are also sent unless `observe_chats: false` (or the optional summary mode) is set. Stored data is metadata only (route, family, model, confidence, timings). `hermes plugins validate` warns about private core imports, so re-run the tests after Hermes upgrades. German-language configuration overview; README in English.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit a09ac2772cc4](https://github.com/haebich/Jev-Router/tree/a09ac2772cc4288723c779e0ff82c7e105f74d0554ce1b8534e72830c30ea647). Inspected the README, LICENSE and `kanban_router.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
