# MCP Playground Online

[All projects](../README.md) · [Web apps](README.md#web-apps)

Commercial browser MCP workspace and eval grader that integrates Jev 1.16 (alongside Nemotron, Gemini Decision 2, and Clef 2) to score MCP agent eval suites.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://mcpplaygroundonline.com/) |
| Tags | `Closed source` · `Freemium` · `Commercial` |
| Product homepage | [Product homepage](https://mcpplaygroundonline.com/) |
| Pricing and access | Commercial freemium SaaS per [pricing](https://mcpplaygroundonline.com/pricing): remote MCP testing is free with no account; AI Agent Studio and MCP evals require an account and spend credits (starter credits included; paid monthly plans and top-ups listed in-app after sign-in). Checked 2026-12-19. |
| Jev evidence | [`blog/decision-models-mcp`](https://mcpplaygroundonline.com/blog/decision-models-mcp) at the pinned source. Vendor documentation read; implementation not inspected (closed source); not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Commercial freemium product; closed source. Implementation was not inspected; Jev 1.16 eval grading is vendor-documented. Check current in-app pricing. Discovered via X ([post](https://x.com/mcpplayground/status/2133836871184908475)). |
| Maintainer | [Nikhil Tiwari / Tech Evolve Consulting](https://mcpplaygroundonline.com/) (`@mcpplayground`). Independently curated. |
| Format | Browser MCP workspace and eval platform + optional desktop app (Closed source) |
| Platform and availability | Web app (plus paid macOS/Windows desktop app with 7-day trial for local/stdio MCP servers) |
| Jev's role | Integrates Jev 1.16 (alongside Nemotron 3.5 Decision, Gemini Decision 2, and Clef 2) as an MCP eval grader returning probability verdicts, paired with an LLM judge to re-grade failures with explanations. |
| Requirements | Browser for remote MCP testing; free account and credits for MCP evals with Jev 1.16. |
| License | Closed source (proprietary SaaS, © 2026 Tech Evolve Consulting) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- You want to test remote MCP servers and grade generated MCP eval suites with Jev 1.16 probability thresholds without wiring up your own eval harness.
- You want a two-tier grading workflow where a fast decision model grades every answer and an LLM judge re-grades failed or borderline cases.

## How it works

Runs MCP agent tasks in the browser and passes task/expected/agent-answer state to Jev 1.16 (or another selected decision model) for fast probability grading, falling back to an LLM judge when explanations are needed for failed answers. Integration evidence: [`blog/decision-models-mcp`](https://mcpplaygroundonline.com/blog/decision-models-mcp).

## Get started

Open mcpplaygroundonline.com to inspect remote MCP servers for free, or sign in to run credit-backed MCP eval suites graded with Jev 1.16.

```sh
# Web app — open in browser:
open https://mcpplaygroundonline.com/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Decision models for MCP eval grading writeup: [mcpplaygroundonline.com/blog/decision-models-mcp](https://mcpplaygroundonline.com/blog/decision-models-mcp)
- Pricing and credit breakdown: [mcpplaygroundonline.com/pricing](https://mcpplaygroundonline.com/pricing)

## Limits and data handling

Closed source and commercial (Freemium). The implementation was not inspected; Jev 1.16 integration is vendor-documented in the linked blog post. Exact monthly plan prices are only visible after sign-in; live eval runs were not tested on the review host.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [live site 2026-12-19](https://mcpplaygroundonline.com/blog/decision-models-mcp). Read vendor blog post (mcpplaygroundonline.com/blog/decision-models-mcp), pricing page, and X announcement; closed-source implementation and live evals were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
