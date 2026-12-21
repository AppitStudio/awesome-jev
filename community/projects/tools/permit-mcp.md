# PermitMCP

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Execution-control layer for MCP agents combining deterministic policy, optional Jev decisions, human approval and one-use execution permits.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/qinpei-dev/permit-mcp) |
| Maintainer | [qinpei-dev](https://github.com/qinpei-dev). Independently curated. |
| Format | Python MCP server (MIT) |
| Requirements | Python 3.11+; a TypeSafe key only for real Jev decisions. |
| License | [MIT](https://github.com/qinpei-dev/permit-mcp/blob/fb2bf3980073791a1b120de1fd0b415c4add9066/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev/typesafe.py`](https://github.com/qinpei-dev/permit-mcp/blob/fb2bf3980073791a1b120de1fd0b415c4add9066/src/jev/typesafe.py) at the pinned commit. |

## When to use

- You want an MCP tool gate that allows, reviews or denies proposed actions before they run.
- You want Jev as an optional second opinion that cannot override a deterministic deny.

## How it works

Proposed actions pass a policy chain; `DENY` stops before Jev, `REVIEW` waits for caller approval, `ALLOW` yields a one-use permit. Jev is an optional provider via `https://api.typesafe.ai/v1/systemone`; without `JEV_API_KEY` a local mock is used. The README says it is not a general MCP proxy or OS sandbox. Integration evidence: [`src/jev/typesafe.py`](https://github.com/qinpei-dev/permit-mcp/blob/fb2bf3980073791a1b120de1fd0b415c4add9066/src/jev/typesafe.py).

## Get started

Install the tagged source and run the offline showcase; configure a Jev key only for real decisions.

```sh
python -m pip install "git+https://github.com/qinpei-dev/permit-mcp.git@v0.5.0"
permit-mcp
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/qinpei-dev/permit-mcp/blob/fb2bf3980073791a1b120de1fd0b415c4add9066/src/jev/typesafe.py](https://github.com/qinpei-dev/permit-mcp/blob/fb2bf3980073791a1b120de1fd0b415c4add9066/src/jev/typesafe.py)
- Project README: [github.com/qinpei-dev/permit-mcp/blob/fb2bf3980073791a1b120de1fd0b415c4add9066/README.md](https://github.com/qinpei-dev/permit-mcp/blob/fb2bf3980073791a1b120de1fd0b415c4add9066/README.md)

## Limits and data handling

Application-layer controls only, per the README; not a sandbox. Real Jev calls send the projected safe arguments to TypeSafe and are billed.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit fb2bf3980073](https://github.com/qinpei-dev/permit-mcp/tree/fb2bf3980073791a1b120de1fd0b415c4add9066). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
