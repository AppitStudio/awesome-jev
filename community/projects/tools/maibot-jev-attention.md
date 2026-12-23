# maibot-jev-attention

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

MaiBot group-chat plugin (Chinese README) that uses TypeSafe Jev via OpenRouter or TypeSafe API to decide whether an unmentioned message is a follow-up directed at the bot.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/HexatomicRing/maibot-jev-attention) |
| Maintainer | [HexatomicRing](https://github.com/HexatomicRing). Independently curated. |
| Format | Python MaiBot plugin (Chinese docs, MIT) |
| Requirements | Windows desktop MaiBot, Python with Tk, `pywin32>=306`, `httpx>=0.27,<1`, and an OpenRouter or TypeSafe API key (stored in Windows Credential Manager). |
| License | [MIT](https://github.com/HexatomicRing/maibot-jev-attention/blob/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/HexatomicRing/maibot-jev-attention/blob/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07/jev.py) at the pinned commit. |

## When to use

- You run MaiBot in group chats and want it to catch natural follow-up messages without requiring `@` mentions on every turn.
- You want a small Python example of combining a 300-second follow-up window with Jev probability thresholds (`>= 0.65`) and automatic fallback.

## How it works

After MaiBot speaks or is mentioned, the plugin monitors group messages for 300 seconds; `jev.py` sends sanitized recent context (up to 12 messages, links/keys masked) to Jev (`jev-1.16` on OpenRouter or `jev-1.16.0` on TypeSafe) and wakes MaiBot only when follow-up/join probabilities meet the threshold, falling back to MaiBot's default scheduler on timeout. Integration evidence: [`jev.py`](https://github.com/HexatomicRing/maibot-jev-attention/blob/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07/jev.py).

## Get started

```sh
# Download release archive into MaiBot/plugins/local_jev-attention/
# Install httpx and pywin32 in MaiBot's Python environment
# Configure provider/model and API key in the MaiBot WebUI
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/HexatomicRing/maibot-jev-attention/blob/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07/jev.py](https://github.com/HexatomicRing/maibot-jev-attention/blob/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07/jev.py)
- Project README: [github.com/HexatomicRing/maibot-jev-attention/blob/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07/README.md](https://github.com/HexatomicRing/maibot-jev-attention/blob/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07/README.md)

## Limits and data handling

Windows desktop only; README is in Chinese. Group chat snippets (up to 12 recent messages, truncated to 320 chars each) are sent to OpenRouter or TypeSafe and may contain sensitive text despite basic link/key masking; provider charges apply. Not run on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 9acdc4e5cc86](https://github.com/HexatomicRing/maibot-jev-attention/tree/9acdc4e5cc862e8cfce2c7d93b4839e67773ad07). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
