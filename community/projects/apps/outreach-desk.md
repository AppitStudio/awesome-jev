# outreach-desk by Owen Alderson (a self-hosted cold-email desk where Claude writes drafts, Jev checks each draft, rates lead fit and labels replies, and you approve every send)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A self-hosted outreach app installed with pipx: contacts, networking or sales campaigns with follow-up sequences, a review queue, sending through your own mailbox, IMAP reply sync, a pipeline board and analytics, plus an n8n node. Claude writes first emails and follow-ups only from facts you gave about each contact. Jev checks each draft for clichés, invented facts, unclear asks and tone, scores how well a lead fits the campaign, and labels replies (interested, meeting request, unsubscribe, bounce and so on). Nothing is sent until you approve that exact draft, any reply stops the sequence, and low-confidence decisions go to you.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/owen-alderson/outreach-desk) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://pypi.org/project/outreach-desk/) |
| Pricing and access | Free to self-host. You supply an Anthropic key (required) and optionally a TypeSafe key; without it, the same questions are answered by Claude Haiku through TypeSafe's system-one-adapter. PyPI 2.0.2, checked 2026-12-07. |
| Jev evidence | [`outreach_desk/decisions.py`](https://github.com/owen-alderson/outreach-desk/blob/ed7260dc269d60ea5c3138d76e02bce803f57c10/outreach_desk/decisions.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Owen Alderson](https://github.com/owen-alderson). Independently curated. |
| Format | Python web app (`pipx install outreach-desk`) with an n8n community node |
| Platform and availability | Self-hosted web app on your own machine or server (FastAPI + HTMX), installed from PyPI; Docker files included. |
| Jev's role | Checks drafts with yes/no and score questions, rates lead fit and seniority, and labels each reply with a choice question; low-confidence answers are routed to you. |
| Requirements | Python with pipx, an Anthropic API key, a TypeSafe API key for Jev decisions, and SMTP/IMAP access to your mailbox to send and sync replies. |
| License | [MIT](https://github.com/owen-alderson/outreach-desk/blob/ed7260dc269d60ea5c3138d76e02bce803f57c10/LICENSE) |

## When to use

- Founders, job-seekers and small sales teams who want personalised outreach with a human approving every email.
- Mismatch: bulk email blasting; daily caps, send windows and per-draft approval are built in.

## How it works

`outreach_desk/decisions.py` defines `Noul`, `Score` and `Choice` questions with `typesafe-sdk` and sends them with `TypeSafeClient` when `TYPESAFE_API_KEY` is set; otherwise it falls back to `SystemOneAdapterClient` on Claude Haiku. Thresholds decide whether a draft is pre-approved for your review or flagged. Integration evidence: [`outreach_desk/decisions.py`](https://github.com/owen-alderson/outreach-desk/blob/ed7260dc269d60ea5c3138d76e02bce803f57c10/outreach_desk/decisions.py).

## Get started

Install from PyPI, set your keys and open the local app.

```sh
pipx install outreach-desk
export ANTHROPIC_API_KEY=sk-ant-...
export TYPESAFE_API_KEY=...   # optional: Jev makes the decisions
outreach-desk   # opens http://127.0.0.1:8000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- n8n node: [github.com/owen-alderson/outreach-desk/tree/ed7260dc269d60ea5c3138d76e02bce803f57c10/n8n-node](https://github.com/owen-alderson/outreach-desk/tree/ed7260dc269d60ea5c3138d76e02bce803f57c10/n8n-node)
- PyPI package: [pypi.org/project/outreach-desk/](https://pypi.org/project/outreach-desk/)

## Limits and data handling

Contact facts and drafts go to Anthropic, and to TypeSafe when Jev is enabled; replies are read from your mailbox over IMAP. Check cold-email laws (such as CAN-SPAM and GDPR) for your use. Without a TypeSafe key, Jev is not used.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit ed7260dc269d](https://github.com/owen-alderson/outreach-desk/tree/ed7260dc269d60ea5c3138d76e02bce803f57c10). Inspected the README, LICENSE and `outreach_desk/decisions.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
