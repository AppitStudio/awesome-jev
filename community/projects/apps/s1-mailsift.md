# SystemOne Mailsift by Naraku J (an IMAP mail sorter that asks a decision model, Jev via OpenRouter or a local model, for each message's category)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

A standard-library Python script you run on a schedule. It reads IMAP folders over TLS, asks a decision model for one category and a probability per category for each message (text, and images with Pillow), and moves a message only when its winning category has a routing rule and clears its threshold; everything else stays where it is and unread. Dry-run by default, with a lock file against overlapping runs. Two backends: a local oMLX `/v1/systemone` server (the default) or OpenRouter's Decisions API, where the default model is TypeSafe's Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Narakuku/s1-mailsift) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Narakuku/s1-mailsift#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. The default backend is a local oMLX model; the Jev path needs your own OpenRouter key, billed to your account. Checked 2026-12-08. |
| Jev evidence | [`mailsift.py`](https://github.com/Narakuku/s1-mailsift/blob/cb255173363bdb4b7d5c7a8c11606052d1b7be57/mailsift.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Naraku J](https://github.com/Narakuku). Independently curated. |
| Format | Python CLI (standard library) |
| Platform and availability | Python script for macOS or Linux (cron, launchd or another scheduler); any IMAP mailbox. |
| Jev's role | On the OpenRouter backend, Jev (`typesafe/jev-1.14`) picks each message's category with probabilities; the script applies your thresholds and rules. |
| Requirements | Python 3.10+, IMAP credentials, and either a local oMLX server with a decision model or an OpenRouter API key for Jev. |
| License | [MIT](https://github.com/Narakuku/s1-mailsift/blob/cb255173363bdb4b7d5c7a8c11606052d1b7be57/LICENSE) |

## When to use

- People who want ads or other categories filed out of an inbox by a calibrated classifier, with a dry run first.
- Mismatch: anyone who doesn't want email content sent to a cloud provider; use the local backend instead.

## How it works

`mailsift.py` posts each message to `https://openrouter.ai/api/alpha/decisions` with model `typesafe/jev-1.14` when `BACKEND=openrouter` (and sizes images to Jev's 28-pixel grid); with `BACKEND=omlx` it calls a local `/v1/systemone` server instead. Integration evidence: [`mailsift.py`](https://github.com/Narakuku/s1-mailsift/blob/cb255173363bdb4b7d5c7a8c11606052d1b7be57/mailsift.py).

## Get started

Clone, copy the env file, point it at your mailbox, pick the OpenRouter backend for Jev, and dry-run first.

```sh
git clone https://github.com/Narakuku/s1-mailsift.git && cd s1-mailsift
cp .env.example .env   # IMAP_HOST, IMAP_USER, IMAP_PASS, BACKEND=openrouter, OPENROUTER_API_KEY
python mailsift.py --list-folders
python mailsift.py     # dry run: prints decisions, moves nothing
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Configuration reference: [github.com/Narakuku/s1-mailsift/blob/cb255173363bdb4b7d5c7a8c11606052d1b7be57/README.md](https://github.com/Narakuku/s1-mailsift/blob/cb255173363bdb4b7d5c7a8c11606052d1b7be57/README.md)
- Runner script: [github.com/Narakuku/s1-mailsift/blob/cb255173363bdb4b7d5c7a8c11606052d1b7be57/run_mailsift.sh](https://github.com/Narakuku/s1-mailsift/blob/cb255173363bdb4b7d5c7a8c11606052d1b7be57/run_mailsift.sh)

## Limits and data handling

On the OpenRouter backend, message text (and images when enabled) goes to OpenRouter and TypeSafe. The local oMLX backend keeps mail on your machine but does not use Jev. Store IMAP passwords carefully; the script reads them from `.env`.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit cb255173363b](https://github.com/Narakuku/s1-mailsift/tree/cb255173363bdb4b7d5c7a8c11606052d1b7be57). Inspected the README, LICENSE and `mailsift.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
