# Browser Use Permission Layer by 49Agents (lets a browser agent read and click freely but stops for your OK before it pays, sends, deletes, uploads or accepts terms, with Jev judging the unclear steps)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A Python permission layer that sits between a browser-driving agent and the browser. Every step becomes one action such as `click button "Place order" on shop.example/checkout`; your own regex rules and free built-in rules settle most steps, and Jev judges the clicks and page-changing scripts that are left. Steps that would commit something wait for your yes in the terminal, the agent's own approval prompt, a file queue or a callback. It fails closed, caps Jev spending (default $3) and writes every decision to an audit log. Adapters cover Claude Code, MCP, Playwright and agent-browser; the maintainer reports zero unapproved submissions across seven live test scenarios.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/49Agents/browser-use-permission-layer) |
| Maintainer | [49Agents](https://github.com/49Agents) (Alp, [49agents.com](https://49agents.com)). Independently curated. |
| Format | Python package (no core dependencies) with agent adapters and a CLI |
| Requirements | Python 3.10+; a TypeSafe API key for the Jev step (without one, every step that is not plainly safe asks you). |
| License | [Unlicense](https://github.com/49Agents/browser-use-permission-layer/blob/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/49agents/status/2129668533239861624)). |
| Jev evidence | [`browser_agent_permissions/jev.py`](https://github.com/49Agents/browser-use-permission-layer/blob/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30/browser_agent_permissions/jev.py) at the pinned commit. |

## When to use

- Anyone letting Claude Code, an MCP browser or a Playwright agent use real accounts who wants payments, messages, deletions and uploads to wait for a person.
- Mismatch: a hard security boundary against a hostile agent; it judges the actions it is shown and relies on the adapters seeing every step.

## How it works

`browser_agent_permissions/jev.py` posts each unclear step to `https://api.typesafe.ai/v1/systemone` (model `jev-1.14.0`) with a yes/no question on whether it commits something hard to undo and a choice question on what the action does; the two probabilities are combined and anything at 0.55 or above asks you. Answers are cached on disk, spending is tracked against a hard cap, and errors, timeouts or a reached cap all fall back to asking. Integration evidence: [`browser_agent_permissions/jev.py`](https://github.com/49Agents/browser-use-permission-layer/blob/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30/browser_agent_permissions/jev.py).

## Get started

Install the tagged release, add your TypeSafe key and judge a single step from the command line, then wire in the adapter for your agent.

```sh
pip install "browser-agent-permissions @ git+https://github.com/49Agents/browser-use-permission-layer@v0.1.0"
export TYPESAFE_API_KEY=<your-key>
python3 -m browser_agent_permissions check '{"verb":"click","role":"button","name":"Pay $40","page_url":"https://shop.example/checkout"}'
python3 -m browser_agent_permissions spend   # Jev spending so far
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live-agent rig and results: [github.com/49Agents/browser-use-permission-layer/blob/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30/rig/README.md](https://github.com/49Agents/browser-use-permission-layer/blob/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30/rig/README.md)
- Built-in free rules: [github.com/49Agents/browser-use-permission-layer/blob/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30/browser_agent_permissions/system0.py](https://github.com/49Agents/browser-use-permission-layer/blob/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30/browser_agent_permissions/system0.py)
- Maker's launch post on X: [x.com/49agents/status/2129668533239861624](https://x.com/49agents/status/2129668533239861624)

## Limits and data handling

Each unclear step (element name, page URL and filled-in field names) goes to TypeSafe with your key. Jev's probability is a judgement, not a guarantee; the maintainer's results come from local test sites. The README install line still uses the repository's earlier name, which GitHub redirects.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit d8f2dbd7dc77](https://github.com/49Agents/browser-use-permission-layer/tree/d8f2dbd7dc7777de9e896624d058ddcdc48f1f30). Inspected the README, LICENSE and `browser_agent_permissions/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
