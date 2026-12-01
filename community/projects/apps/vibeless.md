# Vibeless by Vibeless LLC (desktop project manager for Claude Code, Codex, Cursor and OpenCode; paid plans add Jev checks that flag scope drift on each finished ticket)

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Desktop app that keeps specs, decisions, constraints, phases and tickets outside the agent's memory and serves them to coding agents through a local MCP server and hooks, so every session starts with the project record and agents cannot rewrite the rules. Recorder hooks log the files, commands and prompts of each ticket into a receipt, and a free deterministic drift check flags work that leaves the ticket. On paid plans Jev then reads each new ticket receipt and flags scope drift or a ticket whose text is out of date.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://www.vibeless.pro/) |
| Tags | `Closed source` · `Freemium` · `Commercial` |
| Product homepage | [vibeless.pro](https://www.vibeless.pro/) |
| Pricing and access | Free plan (one project, no AI features); Basic $9.99/mo, Pro $29.99/mo, Developer $59.99/mo with monthly AI credits and a 7-day trial; team plans $29.99 and $79.99 per seat per month. Jev checks are on every paid plan and use credits. See the [pricing page](https://www.vibeless.pro/pricing). Checked 2026-12-01. |
| Jev evidence | Vendor statements: the [pricing page](https://www.vibeless.pro/pricing) lists "Jev checks on ticket receipts" on every paid plan, the [Logs docs](https://www.vibeless.pro/docs/logs) describe which receipt files are sent to Jev, the [Data & Security docs](https://www.vibeless.pro/docs/data-security) say receipts go through the Vibeless cloud to "Jev, an AI judge made by TypeSafe", and the company's [X post](https://x.com/VibelessLLC/status/2127587124245570032) credits @typesafeai. The implementation was not inspected. |
| Disclosure | Closed source, commercial product with a free plan and paid plans. Source was not inspected; Jev use is the vendor's public statement, not independently observed API traffic. Independently curated for Awesome Jev; no affiliation or commercial relationship with the vendor. Inclusion is not an endorsement or a purchase recommendation. Discovered via X ([post](https://x.com/VibelessLLC/status/2127587124245570032)). |
| Maintainer | Vibeless LLC (Oregon; founded by David Waight per the [About page](https://www.vibeless.pro/about)); [@VibelessLLC](https://x.com/VibelessLLC/status/2127587124245570032) on X. |
| Format | Tauri desktop app with a local MCP server and agent hooks. |
| Platform and availability | Windows 10+ (64-bit) and macOS 13.3+ on Apple silicon; works with Claude Code, Codex, Cursor, OpenCode and GitHub Copilot (Antigravity and Gemini CLI experimental). |
| Jev's role | Reads each finished ticket receipt (only files written for that ticket) and flags scope drift or an outdated ticket; the deterministic drift check runs first and stays free. |
| Requirements | A supported coding agent; a paid plan for Jev checks and the AI features; a Vibeless account. |
| License | Proprietary app and service; no public source. |

## When to use

Use Vibeless if coding agents work on a project for weeks and you want specs, decisions and non-goals delivered to every session, with each ticket's work checked for drift. Mismatch: if you need an open-source or fully offline tool, or you do not want ticket receipts sent to a vendor cloud.

## How it works

Per the vendor, one click connects an agent to the local MCP server and installs recorder hooks. Hooks post file writes, shell commands and turn ends to the app, which builds a receipt per ticket without an LLM and sorts each file as explained or unexplained. On a paid plan, only the files written for that ticket are sent through the Vibeless cloud to Jev, which flags scope drift or an outdated ticket; receipts with nothing to judge are not sent. Other AI features run on Anthropic through the Vibeless cloud. No API calls, questions or thresholds were observed for this listing.

## Get started

Download the signed installer for Windows or macOS from the [download page](https://www.vibeless.pro/download), check its published SHA-256, then follow the [getting started guide](https://www.vibeless.pro/docs/getting-started). Jev checks need a paid plan (7-day trial).

## Examples and demos

- Vendor test write-up linked from the homepage ([vibeless.pro](https://www.vibeless.pro/)): two identical agents given the same spec, one with Vibeless (vendor claim, not verified).
- Logs and Jev checks documentation: [vibeless.pro/docs/logs](https://www.vibeless.pro/docs/logs).

## Limits and data handling

Closed source: how Jev is called and what it sees were not inspected beyond the vendor docs. The docs say Jev checks send ticket receipts through the Vibeless cloud to TypeSafe, which is listed as a sub-processor, with no account identifier and no training on inputs or outputs (vendor claims, not verified). Jev checks use plan credits. Crash reports are on by default. A drift flag is a review aid, not a security boundary.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) with AI assistance. Primary sources: [vibeless.pro](https://www.vibeless.pro/), the [pricing page](https://www.vibeless.pro/pricing), the [download page](https://www.vibeless.pro/download), the [Logs](https://www.vibeless.pro/docs/logs) and [Data & Security](https://www.vibeless.pro/docs/data-security) docs and the [About page](https://www.vibeless.pro/about) (all fetched 2026-12-01), and the company's [X post](https://x.com/VibelessLLC/status/2127587124245570032) (2026-12-01). No download, sign-up or live use. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims.
