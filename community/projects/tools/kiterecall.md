# KiteRecall

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

CLI that remembers pages you have visited and takes an AI agent back to them: Jev picks an entry page from a per-project phonebook or your Chrome history, opens it in a background tab, and later judges whether the page was useful before saving it.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kitepon/kiterecall) |
| Maintainer | [kitepon](https://github.com/kitepon). Independently curated. |
| Format | Python CLI and MCP server, MIT |
| Requirements | macOS, Windows or Linux; Python and uv; Google Chrome; a TypeSafe API key. |
| License | [MIT](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/kiterecall/typesafe.py](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/src/kiterecall/typesafe.py), [src/kiterecall/phonebook.py](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/src/kiterecall/phonebook.py) at the pinned commit. |

## When to use

- You want coding agents to return to pages that were useful before.
- You want Jev to choose and later judge browser entry pages.

## How it works

kiterecall open asks Jev to choose the entry URL among phonebook and history candidates; kiterecall keep asks Jev whether the page was useful and saves it only then. src/kiterecall/typesafe.py calls `https://api.typesafe.ai/v1/systemone`. The calling agent operates the opened tab. Integration evidence: [src/kiterecall/typesafe.py](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/src/kiterecall/typesafe.py), [src/kiterecall/phonebook.py](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/src/kiterecall/phonebook.py) at the pinned commit.

## Get started

```sh
kiterecall open 'Show the Example Domain page'
```

The README marks it as a preview and as the successor of jev-bookmarks. Not run on the review host.

## Examples and demos

- README.en.md: [README.en.md](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/README.en.md)
- Jev integration: [src/kiterecall/typesafe.py](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/src/kiterecall/typesafe.py)
- Jev integration: [src/kiterecall/phonebook.py](https://github.com/kitepon/kiterecall/blob/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59/src/kiterecall/phonebook.py)

## Limits and data handling

Preview version. Page titles and URLs sent for decisions go to TypeSafe, and calls may incur charges. It succeeds kitepon/jev-bookmarks, which is listed separately; unlike that project, the calling agent operates the page.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit bab3ea7b7ff1](https://github.com/kitepon/kiterecall/tree/bab3ea7b7ff1e3f14a21f9a89aaa36e6292aee59). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
