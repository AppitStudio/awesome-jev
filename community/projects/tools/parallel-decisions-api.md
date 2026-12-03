# Parallel Decisions API (typed answers grounded in live web search; Parallel says Jev powers it)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Parallel's Decisions API takes a state (for example a company and its website) and up to 100 named Noul, Choice or Score questions, searches the live web for evidence and returns typed answers with probabilities and cited sources in one call. Parallel announced on 2026-12-02 that Jev now powers it. It is also available as the free `web_decisions` tool in Parallel's MCP server.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://parallel.ai/products/decisions) |
| Maintainer | [Parallel Web Systems](https://parallel.ai). Independently curated. |
| Format | Hosted REST API (`POST https://api.parallel.ai/v1/decisions`) and MCP tool (`web_decisions`), commercial |
| Requirements | A Parallel API key (`x-api-key`); the playground and the MCP tool work without one at lower limits. |
| License | Closed source. No public implementation. |
| Pricing and access | The product page lists $1 per 1,000 requests and up to 100 questions per call; a free playground and free MCP use with no account. Checked 2026-12-04. |
| Disclosure | Closed source and commercial. AI-assisted catalog review; no affiliation with Parallel or TypeSafe. Listing is not an endorsement. No live request was made on the review host. Discovered via X ([post](https://x.com/p0/status/2128175193071960542)). |
| Jev evidence | Vendor claim: Parallel's [announcement on X](https://x.com/p0/status/2128175193071960542) (2026-12-02): "Jev now powers the Parallel Decisions API. Under the hood, Decisions uses @typesafeai's Jev with live web search". The [docs quickstart](https://docs.parallel.ai/decisions/decisions-quickstart) and product page do not name the model. The implementation could not be inspected. |

## When to use

- Enrichment, eligibility checks and agent guardrails where the answer depends on current facts on the web, not only on text you already have.
- Mismatch: questions answerable from your own input alone; call Jev directly, which Parallel's own benchmark shows scoring about the same on in-input questions.

## How it works

Send `state` and named `questions` to `/v1/decisions`. Parallel searches and selects evidence, then answers each question (Noul: probability the condition is true; Choice: one option with probabilities; Score: a position on your rubric) and returns the sources it used. Parallel says a typical response takes under a second.

## Get started

```sh
curl https://api.parallel.ai/v1/decisions \
  -H "Content-Type: application/json" \
  -H "x-api-key: $PARALLEL_API_KEY" \
  -d '{"state": {"company": "Clay", "website": "https://www.clay.com"}, "questions": {"has_cli": {"type": "noul", "instructions": "Does Clay offer an official command-line interface (CLI)?"}}}'
```

This is the sample request from Parallel's [quickstart](https://docs.parallel.ai/decisions/decisions-quickstart). Live requests are billed by Parallel. This command was not run on the review host.

## Examples and demos

- [Playground](https://platform.parallel.ai/play/decisions)
- [Decisions quickstart](https://docs.parallel.ai/decisions/decisions-quickstart)
- [PWS-Decisions benchmark write-up](https://parallel.ai/blog/pws-decisions-benchmark)

## Limits and data handling

Your state and questions go to Parallel, which searches the web and runs the model. Benchmark figures on the product page (PWS-Decisions and JevBench) are Parallel's own. Which Jev version runs, and how, is not documented publicly.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) from Parallel's announcement post, product page and docs quickstart. Closed source; no live request made. Catalog checks (`npm run check`) ran locally; they verify navigation, not vendor claims. AI-assisted review.
