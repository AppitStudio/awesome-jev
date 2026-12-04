# jev-browser-bridge

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Bridge any CDP-speaking browser—cloud, local, or self-hosted, including no-render engines—into Jev browser automation, with verified runs across many providers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lexmount/jev-browser-bridge) |
| Maintainer | [lexmount](https://github.com/lexmount). Independently curated. |
| Format | Python package/bridge. |
| Requirements | Python 3.11+; a CDP browser endpoint; TypeSafe Jev for action choice. |
| License | [Apache-2.0](https://github.com/lexmount/jev-browser-bridge/blob/837b1dbe0fb31d77fb6e8469d65484e3c112869e/LICENSE). |
| Disclosure | AI-assisted catalog review; no affiliation. Listing is not an endorsement. Live multi-browser matrix not re-run. Vendor pass-rate table is upstream-reported. |

## When to use

Use when you need **one Jev browser loop** across cloud/local CDP browsers (including headless/no-render). Prefer [Jev Ultrafast](jev-ultrafast.md) for the core Python browser agent without multi-provider bridging.

## How it works

The bridge adapts browser CDP sessions so Jev can complete the same web tasks across providers. The upstream README reports [MiniWoB++ results](https://github.com/lexmount/jev-browser-bridge/blob/837b1dbe0fb31d77fb6e8469d65484e3c112869e/README.md#results): 86 tasks × 2 seeds = 172 seeded episodes per browser, with documented exceptions (Cloudflare Kitesurf episodes are unseeded, Obscura cannot start 18 of the tasks, and 44 MiniWoB++ tasks that need pointer positions, drags or drawing are excluded). These are upstream-reported numbers.

Besides Moli, Browserbase and local CDP, [`connect()`](https://github.com/lexmount/jev-browser-bridge/blob/837b1dbe0fb31d77fb6e8469d65484e3c112869e/jev_browser_bridge/session.py#L177) accepts a `ws://` / `wss://` URL (or an `http(s)://` address that serves `/json/version`) from a browser you already run. It reuses an existing page when there is one and, on exit, closes only a page it created.

## Get started

```sh
git clone https://github.com/lexmount/jev-browser-bridge.git
cd jev-browser-bridge
git checkout 837b1dbe0fb31d77fb6e8469d65484e3c112869e
# follow README “Plug in a browser” for Moli, Browserbase, local CDP or a browser you already run (pass its ws:// or wss:// URL)
```

## Examples and demos

- README MiniWoB++ results table (seven browsers) plus live-site connection notes for more CDP browsers.
- Overview asset diagram.

## Limits and data handling

Page content and task goals reach TypeSafe. Cloud browser vendors may also receive session traffic. Because the bridge can act on an already-open tab, use a dedicated test browser and keep its CDP URL in a secret environment variable.

## Review and maintenance

Reviewed **2026-09-24** (Europe/Sofia) at [commit 0d34c80](https://github.com/lexmount/jev-browser-bridge/tree/0d34c80a70bb8b64d4f3f4a4fba285b763d168bf). AI-assisted README inspection; live CDP/Jev not run.

Updated **2026-12-05** (Europe/Sofia) at [commit 837b1dbe0fb3](https://github.com/lexmount/jev-browser-bridge/tree/837b1dbe0fb31d77fb6e8469d65484e3c112869e) after a correction report ([#3718](https://github.com/AppitStudio/awesome-jev/issues/3718)): benchmark description and existing-browser connection notes re-read from the README and `session.py`; nothing was run on the review host.

Related: [Jev Ultrafast](jev-ultrafast.md), [jev-qa (moonshot-partners)](moonshot-partners-jev-qa.md).
