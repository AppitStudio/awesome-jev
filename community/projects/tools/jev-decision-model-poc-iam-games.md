# Decision model POC: LLM only vs LLM + Jev by iam-games (a Thai + English RAG chatbot built twice to measure cost, latency and quality when Jev makes the small decisions)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

One small Thai + English RAG chatbot built twice with Mastra: in A, Gemini (`gemini-3.5-flash-lite`, structured output) makes every pipeline decision; in B, Jev (`jev-1.14.0`, pinned) decides whether a message is an attack, whether a passage is relevant and whether a passage supports a claim, while the LLM still writes the answer. On the final 50-case run (25 Thai, 25 English, 3 runs each) the authors report B about 3× faster (2.6 s vs 7.8 s per chat) and about 2.7× cheaper, with no quality difference outside the noise but every A quality number slightly higher. B's weak spot was English questions over Thai passages, where Jev's probabilities sat in the 0.3–0.7 band and thresholds dropped needed passages. It also tests Jev as an eval judge next to an LLM judge. Frozen, tagged test sets and a written method are included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/iam-games/jev-decision-model-poc) |
| Maintainer | [iam-games](https://github.com/iam-games) (Patiphan Arphorn). Independently curated. |
| Format | TypeScript (Mastra) experiment, results and method write-up |
| Requirements | Node.js and pnpm; Gemini and TypeSafe keys to rerun the bots (results are committed). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`chatbot/src/mastra/decisions/rag-classifier-jev.ts`](https://github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/chatbot/src/mastra/decisions/rag-classifier-jev.ts) at the pinned commit. |

## When to use

- Deciding whether to move the small classification steps of a RAG pipeline from an LLM to Jev, with an honest account of where it didn't help.
- Mismatch: a ready chatbot to deploy, or results for languages other than Thai and English.

## How it works

`chatbot/src/mastra/decisions/*-jev.ts` send the guardrail, relevance and citation-check decisions to Jev through Mastra's `Classifier`; the matching `*-llm.ts` files are the Gemini baseline, and `decision-calls/01-jev-raw.ts` shows the raw System One call. Integration evidence: [`chatbot/src/mastra/decisions/rag-classifier-jev.ts`](https://github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/chatbot/src/mastra/decisions/rag-classifier-jev.ts).

## Get started

Read the results and method first; rerunning costs live Gemini and TypeSafe calls.

```sh
git clone https://github.com/iam-games/jev-decision-model-poc.git && cd jev-decision-model-poc
# results: results/01-chatbot.md, results/02-eval.md; method: METHOD.md
cd decision-calls && pnpm install && cp .env.example .env  # add keys, then run 01-jev-raw.ts
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results: chatbot comparison: [github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/results/01-chatbot.md](https://github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/results/01-chatbot.md)
- Results: Jev as an eval judge: [github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/results/02-eval.md](https://github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/results/02-eval.md)
- Method: [github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/METHOD.md](https://github.com/iam-games/jev-decision-model-poc/blob/0832a38755636cb9150df8447ae81e9878643c1c/METHOD.md)

## Limits and data handling

Results are the authors' own runs on 50 test cases and their own cost sums from list prices; they were not reproduced here. Test text went to Google and TypeSafe. No licence file, so reuse rights aren't granted.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 0832a3875563](https://github.com/iam-games/jev-decision-model-poc/tree/0832a38755636cb9150df8447ae81e9878643c1c). Inspected the README, the repository root (no licence file) and `chatbot/src/mastra/decisions/rag-classifier-jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
