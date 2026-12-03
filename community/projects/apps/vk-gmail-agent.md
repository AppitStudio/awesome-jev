# Gmail Agent by programmer-vk (invite-only inbox assistant: Jev sorts threads into Respond Now, Today or Do Not Respond; drafts are never sent)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Multi-user, invite-only Gmail assistant. Cheap rules screen each thread first, then Jev answers eight structured questions (needs a reply, urgency, intent, is it automated, does it ask you to decide or pay) and a deterministic policy engine maps the answers to Respond Now, Respond Today or Do Not Respond with a reason. OpenAI gpt-5-nano writes reply drafts into Gmail, which it never sends, and urgent mail triggers Telegram or WhatsApp alerts. Includes an evaluation page against hand-labelled emails and a cost and latency page.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/programmer-vk/email-agent) |
| Tags | `Source available` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://vk-agent.duckdns.org) |
| Pricing and access | Free demo (fictional inbox, no sign-up); source has no licence file; self-hosting uses your own TypeSafe, OpenAI and GCP accounts. Checked 2026-12-03. |
| Jev evidence | [`agent/classify/questions.py`](https://github.com/programmer-vk/email-agent/blob/e80ef31c9f698b1152d70cbe4118bc140beb9105/agent/classify/questions.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [programmer-vk](https://github.com/programmer-vk). Independently curated. |
| Format | Python web app (Gmail push via Pub/Sub) |
| Platform and availability | Self-hosted web app (deploy scripts for a GCP e2-micro); public demo with a fictional inbox. |
| Jev's role | Answers the triage questions for each thread; the policy engine turns them into a list and a reason. |
| Requirements | Python 3.11 or 3.12; Google Cloud project with Gmail API and Pub/Sub; TypeSafe and OpenAI keys; optional Telegram/WhatsApp credentials. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want inbox triage with an explainable reason per thread and drafts they send themselves.
- Mismatch: if you need it to send mail or work without Google Cloud.

## How it works

`agent/classify/questions.py` defines the eight Jev questions with `typesafe_sdk` (`Noul`, `Choice`, `Score`), `agent/classify/jev.py` sends one request per thread (`JEV_MODEL=jev-latest`, daily cap per user) and `agent/classify/policy.py` combines the answers. Integration evidence: [`agent/classify/questions.py`](https://github.com/programmer-vk/email-agent/blob/e80ef31c9f698b1152d70cbe4118bc140beb9105/agent/classify/questions.py).

## Get started

Try the demo, or configure `.env` and run it yourself.

```sh
git clone https://github.com/programmer-vk/email-agent && cd email-agent
pip install -r requirements.txt
cp .env.example .env   # TYPESAFE_API_KEY, OpenAI, Google settings
# see docs/ and deploy/ for the GCP setup
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo: [vk-agent.duckdns.org](https://vk-agent.duckdns.org)
- Roadmap: [github.com/programmer-vk/email-agent/blob/main/ROADMAP.md](https://github.com/programmer-vk/email-agent/blob/main/ROADMAP.md)

## Limits and data handling

Email content goes to TypeSafe (classification) and OpenAI (drafts); alerts carry sender, subject and reason but not the body. The demo uses a fictional inbox and is deleted after its TTL. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit e80ef31c9f69](https://github.com/programmer-vk/email-agent/tree/e80ef31c9f698b1152d70cbe4118bc140beb9105). Inspected the README, licence status (no licence file) and `agent/classify/questions.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
