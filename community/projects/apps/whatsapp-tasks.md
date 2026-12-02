# WhatsApp Tasks by Eric Esposito-Cornelio (turns incoming WhatsApp messages into tasks: Jev decides what is a task, Claude drafts, you review in Telegram)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

Self-hosted Python service that reads incoming WhatsApp messages through Beeper Desktop, asks Jev whether each one is a task, and stores tasks in SQLite with optional TickTick sync. When text alone can finish the job (a translation or a rewrite), Claude Haiku writes a draft, and you approve or reject it in Telegram. Nothing is ever sent back to WhatsApp, and your own messages are not read. The README opens with a frank privacy table of what each service receives.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/EEC14/whatsapp-tasks) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/EEC14/whatsapp-tasks#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; Jev, Claude and other provider calls are billed to your own accounts. Checked 2026-12-02. |
| Jev evidence | [`whatsapp_tasks/jev.py`](https://github.com/EEC14/whatsapp-tasks/blob/dc3683d6e0f444022b8e73d3d7bf6784ec487dee/whatsapp_tasks/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Eric Esposito-Cornelio (EEC14)](https://github.com/EEC14). Independently curated. |
| Format | Python service (`python3 main.py run`) |
| Platform and availability | Self-hosted on your own computer (Python), with Beeper Desktop open and WhatsApp connected. |
| Jev's role | Decides whether each incoming message is a task, using the message, sender, chat type and up to six earlier messages from the last six hours. |
| Requirements | Python 3.10+; Beeper Desktop with WhatsApp and its Desktop API token; a TypeSafe API key; a Telegram bot; optional Anthropic key (drafts) and TickTick token. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who get work requests over WhatsApp and want them captured as tasks with drafts for review.
- Mismatch: anyone who cannot send chat contents to third-party APIs; check that your contacts and local rules allow it.

## How it works

`whatsapp_tasks/jev.py` posts each message with its recent context and a typed question to `https://api.typesafe.ai/v1/systemone`. Integration evidence: [`whatsapp_tasks/jev.py`](https://github.com/EEC14/whatsapp-tasks/blob/dc3683d6e0f444022b8e73d3d7bf6784ec487dee/whatsapp_tasks/jev.py).

## Get started

Clone, fill in `.env` with your tokens, then run it.

```sh
git clone https://github.com/EEC14/whatsapp-tasks && cd whatsapp-tasks
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env && chmod 600 .env   # BEEPER_TOKEN, TYPESAFE_API_KEY, TELEGRAM_*
python3 main.py run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Privacy table: [github.com/EEC14/whatsapp-tasks#privacy-read-this-first](https://github.com/EEC14/whatsapp-tasks#privacy-read-this-first)

## Limits and data handling

Every incoming WhatsApp text, the sender name and recent context go to TypeSafe; accepted tasks go to Anthropic and optionally TickTick; titles and drafts go to Telegram. Messages are stored unencrypted in `tasks.db`. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit dc3683d6e0f4](https://github.com/EEC14/whatsapp-tasks/tree/dc3683d6e0f444022b8e73d3d7bf6784ec487dee). Inspected the README, licence status (no licence file) and `whatsapp_tasks/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
