# JevRAG Gate

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Browser app that retrieves document passages locally and uses Jev to check whether an answer is grounded in them.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shakeel143/jevrag-gate) |
| Maintainer | [shakeel143](https://github.com/shakeel143). Independently curated. |
| Format | Static web app (JavaScript, React) |
| Requirements | Python or another static web server and a modern browser; OpenRouter API key, or the documented TypeSafe Worker route; Node.js 22 for tests. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [app.js](https://github.com/shakeel143/jevrag-gate/blob/251244089a0fed15532eba694326b52629bc3636/app.js) at the pinned commit. |

## When to use

- You want to compare candidate answers against retrieved evidence.
- You want a small example of gating retrieval-augmented answers with several typed questions.

## How it works

Local BM25 search retrieves passages from uploaded documents, and a separate model can generate an answer. Jev then answers four choice questions about grounding, hallucination severity, faithfulness and the gate action. The app passes an answer only when all four fields agree, and it keeps blocked answers visible for comparison. Integration evidence: [app.js](https://github.com/shakeel143/jevrag-gate/blob/251244089a0fed15532eba694326b52629bc3636/app.js) at the pinned commit.

## Get started

```sh
git clone https://github.com/shakeel143/jevrag-gate.git
cd jevrag-gate
python -m http.server 8080 --bind 127.0.0.1
```

Open `http://127.0.0.1:8080`, load the fictional sample, build the index and ask a question. Fixed-answer mode skips generation but still calls an external service to evaluate the answer.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/shakeel143/jevrag-gate/blob/251244089a0fed15532eba694326b52629bc3636/README.md)
- Jev integration: [app.js](https://github.com/shakeel143/jevrag-gate/blob/251244089a0fed15532eba694326b52629bc3636/app.js)

## Limits and data handling

The author recommends restricted test keys and non-sensitive text because keys are held in page memory accessible to page scripts. The TypeSafe route sends the excerpts, answer and TypeSafe key through the author's Worker, which the author says has not been audited. Context over 8,000 characters and answers over 4,000 are rejected. Results are model judgments, not independent fact checking.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 251244089a0f](https://github.com/shakeel143/jevrag-gate/tree/251244089a0fed15532eba694326b52629bc3636). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
