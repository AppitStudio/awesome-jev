# Exa Decisions

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Parameter on Exa's Search API that asks up to 100 typed questions about the results a search retrieves and returns typed answers with probabilities, powered by Jev from TypeSafe. Yes/no (`noul`), `choice` and `score` questions are answered from the top results in the same response, at no charge beyond standard Search pricing.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://exa.ai/products/decisions) |
| Maintainer | [Exa](https://exa.ai). |
| Format | Hosted API parameter (`decisions` on `/search`), with the `exa-py` and `exa-js` SDKs and the dashboard. |
| Requirements | Exa account and API key (`EXA_API_KEY`). No TypeSafe key needed; Jev runs on Exa's side. |
| License | Closed source, part of the hosted Exa product. No public implementation. |
| Pricing and access | Commercial. Decisions add no charge beyond the search type's price; see [Exa pricing](https://exa.ai/pricing) (from $4 per 1,000 Lite searches; a free Starter tier with monthly credits exists). The launch post says Decisions is live for pay-as-you-go users, enterprise access rolls out by mid-December 2026, and it is not yet available on the EU endpoint; whether the free credits cover Decisions was not verified. Checked 2026-12-03. |
| Jev evidence | [Decisions docs](https://exa.ai/docs/search/decisions) ("Exa Decisions is powered by Jev from TypeSafe"), [product page](https://exa.ai/products/decisions), [launch post](https://exa.ai/blog/exa-decisions) and [changelog](https://exa.ai/docs/changelog). Vendor documentation; the implementation could not be inspected. |
| Disclosure | Closed source and commercial. AI-assisted catalog review; no affiliation with Exa or TypeSafe. Listing is not an endorsement. No live request was made on the review host. Discovered via X ([post](https://x.com/ExaAILabs/status/2128180432873357440)). |

## When to use

- Qualify accounts, triage claims or route KYB/KYC cases from live web evidence in one request per subject, with probabilities you can threshold.
- Combine judgments with extracted facts: `outputSchema` can run in the same request for plain values such as dates.
- Mismatch: decisions about text you already have; call Jev directly for that. HIPAA mode and the EU endpoint do not support Decisions yet.

## How it works

Exa runs the search, then Jev reads highlights from the top results (up to 20) and answers every question in a single pass. Each question has a `type`, `instructions` and `criteria`; an optional `decision_prompt` sets how all of them are judged. Answers come back as a probability or a pick with probabilities, or an explicit refusal when the results can't support an answer. Zero data retention is supported.

## Get started

```python
from exa_py import Exa

exa = Exa()  # reads EXA_API_KEY
result = exa.search(
    "Mailgun (https://www.mailgun.com) company",
    num_results=10,
    contents={"highlights": True},
    decisions={"questions": {"is_funded": {"type": "noul", "instructions": "Has this company raised venture funding?"}}},
)
```

Live requests are billed by Exa. This snippet follows the vendor docs and was not run on the review host.

## Examples and demos

- [Decisions guide](https://exa.ai/docs/search/decisions)
- [Launch post with use cases](https://exa.ai/blog/exa-decisions)

## Limits and data handling

Your query, questions and the retrieved page highlights are processed by Exa and its Jev deployment. Answer quality depends on the search results behind it. Up to 100 questions and 15,000 characters of question text per request.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) from Exa's public docs, product page, launch post and changelog. Closed source; no live request made. Catalog checks (`npm run check`) ran locally; they verify navigation, not vendor claims. AI-assisted review.
