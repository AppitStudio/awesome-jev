# Support ticket triage by Soumyajit Surai (masks personal data, Jev routes the ticket and checks the draft, an OpenAI agent writes the reply)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Python support-triage app: Microsoft Presidio masks personal data first, then Jev answers four typed questions in one request (department, frustration, urgency, prompt injection) and plain Python routes the ticket to human review, escalation, priority or normal queue with a matching tone and model tier. An OpenAI supervisor researches approved knowledge-base chunks in Pinecone and drafts a cited reply, and Jev checks the draft (promises an action? grounded?) before it is shown; otherwise the ticket goes to a person. Includes a CLI, a small web form, an evaluation script and offline unit tests.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/soumyajitsurai/ticket-triage-app) |
| Maintainer | [Soumyajit Surai](https://github.com/soumyajitsurai). Independently curated. |
| Format | Python 3.11 app (CLI + FastAPI web form) |
| Requirements | Python 3.11, spaCy `en_core_web_sm`; TypeSafe, OpenAI and Pinecone API keys (LangSmith optional). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`engines.py`](https://github.com/soumyajitsurai/ticket-triage-app/blob/9026a9311763ced609f9e38dee791d5506b44995/engines.py) at the pinned commit. |

## When to use

- Support teams prototyping guarded ticket routing where a model's reply is shown only after typed checks pass.
- Mismatch: a drop-in helpdesk integration; it works on the bundled synthetic tickets.

## How it works

`engines.py` builds a `langchain_typesafe` `TypeSafeClassifier` with `jev-latest` for routing and the final draft check; thresholds live in `config.py`. Integration evidence: [`engines.py`](https://github.com/soumyajitsurai/ticket-triage-app/blob/9026a9311763ced609f9e38dee791d5506b44995/engines.py).

## Get started

Create a virtual environment, add keys to `.env`, index the articles, then triage a ticket.

```sh
git clone https://github.com/soumyajitsurai/ticket-triage-app && cd ticket-triage-app
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && python -m spacy download en_core_web_sm
python ingest.py && python app.py --ticket-id 1
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Project brief and routing rules: [github.com/soumyajitsurai/ticket-triage-app/blob/main/PROJECT_BRIEF.md](https://github.com/soumyajitsurai/ticket-triage-app/blob/main/PROJECT_BRIEF.md)

## Limits and data handling

Masked ticket text goes to TypeSafe and OpenAI, and article text to Pinecone; the bundled tickets are synthetic. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 9026a9311763](https://github.com/soumyajitsurai/ticket-triage-app/tree/9026a9311763ced609f9e38dee791d5506b44995). Inspected the README, licence status (no licence file) and `engines.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
