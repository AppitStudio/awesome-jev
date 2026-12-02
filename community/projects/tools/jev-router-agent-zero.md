# jev_router by twilso24 (Agent Zero plugin that asks Jev how hard each message is and routes it to the right model preset)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Plugin for the Agent Zero framework. Before each chat model call it classifies the message in one Jev batch (task class, complexity, vision needs, whether to delegate) and routes the call to a provider/model preset from your config through a band policy you can edit. Optional extras: mid-chat profile switching with confidence and cooldown rules, fit-aware model choice over the live pool, delegation advice, schedules and chat mentions such as "use free models", a circuit breaker for failing providers, and SQLite telemetry with optional auto-tuning. Any error falls back to the active preset.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/twilso24/jev_router) |
| Maintainer | [twilso24](https://github.com/twilso24). Independently curated. |
| Format | Agent Zero plugin (Python) |
| Requirements | Agent Zero; a TypeSafe API key (the install hook runs `pip install typesafe-sdk`). |
| License | [MIT](https://github.com/twilso24/jev_router/blob/f94f65bb36b65606179386465676e10058f677a7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`helpers/jev.py`](https://github.com/twilso24/jev_router/blob/f94f65bb36b65606179386465676e10058f677a7/helpers/jev.py) at the pinned commit. |

## When to use

- Agent Zero users with several model presets who want per-message routing by difficulty.
- Mismatch: other agent frameworks; it hooks Agent Zero's `chat_model_call_before`.

## How it works

`helpers/jev.py` builds a `typesafe-sdk` client (`jev-latest` by default) and asks the routing questions; `hooks.py` installs the SDK, and the policy is in `routing-policy.yaml`. Integration evidence: [`helpers/jev.py`](https://github.com/twilso24/jev_router/blob/f94f65bb36b65606179386465676e10058f677a7/helpers/jev.py).

## Get started

Install it from the Agent Zero Plugin Manager, then add your TypeSafe key in Settings → External → Jev Router.

```sh
# Agent Zero -> Plugin Manager -> install jev_router
# Settings -> External -> Jev Router -> TypeSafe API key (or TYPESAFE_API_KEY)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/twilso24/jev_router#readme](https://github.com/twilso24/jev_router#readme)

## Limits and data handling

Each routed message goes to TypeSafe. The LICENSE file holds MIT text with literal escape sequences instead of line breaks; GitHub does not detect it.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit f94f65bb36b6](https://github.com/twilso24/jev_router/tree/f94f65bb36b65606179386465676e10058f677a7). Inspected the README, LICENSE and `helpers/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
