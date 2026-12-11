# Gmail Email Classifier Agent by Chain Ring Labs (a self-hosted service that labels unread Gmail with Jev: one yes/no question per label, multi-label, with tunable thresholds)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

A long-running agent that polls a Gmail inbox for unread mail and labels it. Labels and their descriptions live in a JSON file; each email goes to Jev once with one yes/no question per label and one best-fit choice. Every label at or above the label threshold (0.7 by default) is applied, otherwise the best choice if it clears the fallback confidence, otherwise nothing (optionally a review label). Includes a dry-run mode, state persistence so mail isn't reprocessed, a one-call setup check and Docker files.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/chainringlabs/gmailclassifier) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/chainringlabs/gmailclassifier#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build under MIT; you need your own OpenRouter key (Jev `typesafe/jev-1.13`), roughly $0.00007 per email by the author's estimate. Checked 2026-12-11. |
| Jev evidence | [`jev_classifier.py`](https://github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/jev_classifier.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Chain Ring Labs](https://github.com/chainringlabs) (T.J. Greco). Independently curated. |
| Format | Python service (uv / Docker) |
| Platform and availability | Self-hosted Python service (uv or Docker) that polls one Gmail inbox through the Gmail API. |
| Jev's role | Answers one Noul per configured label plus one Choice across all labels (and `None`) for each unread email; code applies thresholds, validates labels against your config and writes them to Gmail. |
| Requirements | Python with uv (or Docker), a Google Cloud OAuth client for the Gmail API, and `OPENROUTER_API_KEY`. |
| License | [MIT](https://github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/LICENSE) |

## When to use

- Personal or small-team Gmail inboxes where you want your own label set applied automatically, with probabilities you can tune.
- Mismatch: Workspace-wide deployment, or mail that must not leave Google.

## How it works

`jev_classifier.py` posts the email (`from`, `subject`, `date`, `body`) and the label questions to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with model `typesafe/jev-1.13` (pinned on purpose; override with `JEV_MODEL`), retries once on timeouts, 429 and 5xx, and returns probabilities to the threshold logic. Integration evidence: [`jev_classifier.py`](https://github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/jev_classifier.py).

## Get started

Clone it, create Gmail OAuth credentials and a token, copy the example label config, set your OpenRouter key, verify with one call, then run it (try `DRY_RUN=true` first).

```sh
git clone https://github.com/chainringlabs/gmailclassifier.git && cd gmailclassifier
cp classifier_config.example.json classifier_config.json
# .env: OPENROUTER_API_KEY=...
uv run python setup_token.py
uv run python verify_setup.py
DRY_RUN=true uv run python main.py --log-level DEBUG
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (labels, thresholds, deployment): [github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/README.md](https://github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/README.md)
- Example label config: [github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/classifier_config.example.json](https://github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/classifier_config.example.json)
- Deployment notes: [github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/DEPLOYMENT.md](https://github.com/chainringlabs/gmailclassifier/blob/6b106e8a196c26fea6fd95e960d468cb6e34d8f2/DEPLOYMENT.md)

## Limits and data handling

Email sender, subject, date and body go to OpenRouter and TypeSafe. The service holds a Gmail OAuth token that can modify labels. Thresholds need tuning on your own mail; the author gives no accuracy figures.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 6b106e8a196c](https://github.com/chainringlabs/gmailclassifier/tree/6b106e8a196c26fea6fd95e960d468cb6e34d8f2). Inspected the README, LICENSE and `jev_classifier.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
