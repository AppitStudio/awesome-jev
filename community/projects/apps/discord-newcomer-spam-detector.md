# Discord newcomer spam detector by Parumezatizu (a Discord bot that watches new members' first messages and uses Jev to flag spam, scams and phishing)

[All projects](../README.md) · [Discord bots](README.md#discord-bots)

A self-hosted Discord bot that watches only new members' first 100 messages (configurable) for spam, scams, phishing and, optionally, abusive or sensitive content. It tries Jev 1.13 Free through OpenCode first, then Jev 1.14 through paid OpenCode Go if you configure a budget, then a local Laya model; a circuit breaker isolates failing backends. Dry run is the default; when enabled, action (timeout by default, or ban) needs both a high-probability Jev verdict and a check of the conversation context, never the local model alone. README in Japanese.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Parumezatizu/discord-spam-detector) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Parumezatizu/discord-spam-detector#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. Jev 1.13 Free on OpenCode is a limited-time offer; OpenCode Go (Jev 1.14) is paid. You supply your own Discord bot token and OpenCode key. Checked 2026-12-06. |
| Jev evidence | [`src/spam_detector/jev.py`](https://github.com/Parumezatizu/discord-spam-detector/blob/693092d676808b1c20271d38a70e1d6865b4457c/src/spam_detector/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Parumezatizu](https://github.com/Parumezatizu). Independently curated. |
| Format | Python 3.11+ Discord bot with a setup CLI, SQLite state and optional local Laya backend |
| Platform and availability | Self-hosted Python bot on your own machine or server, connected to your Discord server. |
| Jev's role | Classifies each watched message (normal, spam, scam, phishing and separate abuse or sensitive questions) with probabilities; only high-probability Jev verdicts plus a context check can trigger a timeout or ban. |
| Requirements | Python 3.11+, a Discord bot token with Message Content and Server Members intents, an OpenCode Console API key; optionally PyTorch for the local Laya fallback. |
| License | [MIT](https://github.com/Parumezatizu/discord-spam-detector/blob/693092d676808b1c20271d38a70e1d6865b4457c/LICENSE) |

## When to use

- Discord server admins who get waves of spam or scam accounts and want new members screened with a cautious, dry-run-first bot.
- Mismatch: full moderation of established members; only newcomers' early messages are watched.

## How it works

`src/spam_detector/jev.py` posts sanitized message text and typed questions to OpenCode's System One endpoint (`opencode.ai/inference/systemone/v1/systemone`, model `jev-1.13-free`), parses the probabilities and treats a missing probability as undecided rather than malicious; `backends.py` chains the free, Go and local backends. Integration evidence: [`src/spam_detector/jev.py`](https://github.com/Parumezatizu/discord-spam-detector/blob/693092d676808b1c20271d38a70e1d6865b4457c/src/spam_detector/jev.py).

## Get started

Install, run the interactive setup (it writes a `.env` with permissions 600), check connectivity, then start the bot.

```sh
git clone https://github.com/Parumezatizu/discord-spam-detector.git && cd discord-spam-detector
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
python -m spam_detector.cli setup
python -m spam_detector.cli selfcheck
python -m spam_detector.cli run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example config: [github.com/Parumezatizu/discord-spam-detector/blob/693092d676808b1c20271d38a70e1d6865b4457c/config.example.yaml](https://github.com/Parumezatizu/discord-spam-detector/blob/693092d676808b1c20271d38a70e1d6865b4457c/config.example.yaml)
- Docs folder: [github.com/Parumezatizu/discord-spam-detector/tree/693092d676808b1c20271d38a70e1d6865b4457c/docs](https://github.com/Parumezatizu/discord-spam-detector/tree/693092d676808b1c20271d38a70e1d6865b4457c/docs)

## Limits and data handling

Sanitized message text goes to OpenCode (and TypeSafe behind it); user and server IDs are stored only as salted hashes locally. The free Jev tier is time-limited and unguaranteed, and the bot does not work around 403 responses. Jev is reached through OpenCode's endpoint, not TypeSafe's API directly.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 693092d67680](https://github.com/Parumezatizu/discord-spam-detector/tree/693092d676808b1c20271d38a70e1d6865b4457c). Inspected the README, LICENSE and `src/spam_detector/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
