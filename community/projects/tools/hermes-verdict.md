# hermes-verdict

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Decision-model plugin for Hermes agents providing typed noul/choice/score judgments for smart approvals, effort routing, pre-tool gates, post-tool review, and cron wake gates.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/andrexibiza/hermes-verdict) |
| Maintainer | [andrexibiza](https://github.com/andrexibiza). Independently curated. |
| Format | Python Hermes agent plugin (stdlib only, MIT) |
| Requirements | Hermes >= 0.23, Python standard library (zero third-party runtime dependencies), and an API key for TypeSafe Jev, OpenCode Go, or another configured System One endpoint. |
| License | [MIT](https://github.com/andrexibiza/hermes-verdict/blob/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`verdict/endpoints.py`](https://github.com/andrexibiza/hermes-verdict/blob/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016/verdict/endpoints.py) at the pinned commit. |

## When to use

- You run Hermes coding or personal agents and want a budgeted, auditable Jev decision layer for tool approval, effort routing, and pre/post-tool checks.
- You want stdlib-only Python integrations for System One endpoints (`/v1/systemone` and `/v1/decisions`) with configurable budgets.

## How it works

The plugin connects Hermes lifecycle hooks to System One endpoints in `verdict/endpoints.py`, issuing typed `noul`, `choice`, and `score` questions for approval decisions, effort routing, pre-tool gates, post-tool review, and cron wake checks while logging explanations and spend. Integration evidence: [`verdict/endpoints.py`](https://github.com/andrexibiza/hermes-verdict/blob/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016/verdict/endpoints.py).

## Get started

```sh
hermes plugins install andrexibiza/hermes-verdict
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/andrexibiza/hermes-verdict/blob/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016/verdict/endpoints.py](https://github.com/andrexibiza/hermes-verdict/blob/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016/verdict/endpoints.py)
- Project README: [github.com/andrexibiza/hermes-verdict/blob/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016/README.md](https://github.com/andrexibiza/hermes-verdict/blob/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016/README.md)

## Limits and data handling

Tool arguments, prompts, and context passed to Verdict hooks are sent to the configured decision provider and may incur charges. The README reports 468 passing pytest tests and benchmark numbers that were not reproduced on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 78b4aaea2eb1](https://github.com/andrexibiza/hermes-verdict/tree/78b4aaea2eb18d3a1e134ac45e8cd7dd5edc0016). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
