# win-cua-mcp

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Windows computer-use MCP server that combines UI Automation snapshots with Jev (jev-1.16.0) System One routing and batched visual actions, with English and Chinese docs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/HanboyLee/win-cua-mcp) |
| Maintainer | [HanboyLee](https://github.com/HanboyLee). Independently curated. |
| Format | Python MCP server (MIT) |
| Requirements | Windows 10/11, Python with uv, an MCP client, and a TypeSafe API key. New (created 2026-12-22) with no stars or releases yet. |
| License | [MIT](https://github.com/HanboyLee/win-cua-mcp/blob/dc0ca110091798635ee6e7b950bf7ecc1d6df32d/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/win_cua_mcp/jev_brain.py`](https://github.com/HanboyLee/win-cua-mcp/blob/dc0ca110091798635ee6e7b950bf7ecc1d6df32d/src/win_cua_mcp/jev_brain.py) at the pinned commit. |

## When to use

- You want an MCP server that lets an agent control Windows apps with Jev doing the fast routing step.
- You want a worked example of a Jev brain module for desktop automation.

## How it works

Six MCP tools use a fast-to-slow tiering: UIA bulk cache diffing first, then Jev for routing and visual decisions through the TypeSafe SDK in `jev_brain.py`. The README includes an agent install guide and offline checks. Integration evidence: [`src/win_cua_mcp/jev_brain.py`](https://github.com/HanboyLee/win-cua-mcp/blob/dc0ca110091798635ee6e7b950bf7ecc1d6df32d/src/win_cua_mcp/jev_brain.py).

## Get started

```sh
git clone https://github.com/HanboyLee/win-cua-mcp.git
cd win-cua-mcp
uv sync
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/HanboyLee/win-cua-mcp/blob/dc0ca110091798635ee6e7b950bf7ecc1d6df32d/src/win_cua_mcp/jev_brain.py](https://github.com/HanboyLee/win-cua-mcp/blob/dc0ca110091798635ee6e7b950bf7ecc1d6df32d/src/win_cua_mcp/jev_brain.py)
- Project README: [github.com/HanboyLee/win-cua-mcp/blob/dc0ca110091798635ee6e7b950bf7ecc1d6df32d/README.md](https://github.com/HanboyLee/win-cua-mcp/blob/dc0ca110091798635ee6e7b950bf7ecc1d6df32d/README.md)

## Limits and data handling

This tool controls your Windows desktop and can capture screens that are sent to TypeSafe; use a throwaway account or VM first. README performance numbers are the author's own and were not reproduced.

## Review and maintenance

Reviewed **2026-12-22** (Europe/Sofia) at [commit dc0ca1100917](https://github.com/HanboyLee/win-cua-mcp/tree/dc0ca110091798635ee6e7b950bf7ecc1d6df32d). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
