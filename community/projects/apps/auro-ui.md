# Auro UI

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted chat application where Jev selects whether each answer appears as text, a table, a chart or an interactive interface.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aurotrone/auro-ui) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/aurotrone/auro-ui](https://github.com/aurotrone/auro-ui) — source repository; run from source. |
| Pricing and access | [Source repository](https://github.com/aurotrone/auro-ui); self-hosting has no app purchase fee, while OpenAI and TypeSafe usage is billed to your provider accounts. Checked 2027-01-02. |
| Jev evidence | [apps/agent/src/visualization_router.py](https://github.com/aurotrone/auro-ui/blob/8f865dc2aec185f079a67caeaef0f3bb1b02c740/apps/agent/src/visualization_router.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [aurotrone](https://github.com/aurotrone). Independently curated. |
| Format | Web application |
| Platform and availability | Web; self-hosted from source. |
| Jev's role | Jev (jev-latest) chooses the presentation and renderer for every user turn; an OpenAI model writes the answer and generates interactive content. |
| Requirements | Node.js 22+, pnpm 9+, Python 3.12+ and uv; OPENAI_API_KEY and TYPESAFE_API_KEY, or both keys entered in the chat header. |
| License | [MIT](https://github.com/aurotrone/auro-ui/blob/8f865dc2aec185f079a67caeaef0f3bb1b02c740/LICENSE) |

## When to use

- You want a chat interface that renders answers as interactive visuals.
- You are building generative UI and want an example of using Jev to select a renderer.

## How it works

The Python agent sends conversation context to Jev as a Choice question over presentation types. Text and basic tables use text or A2UI rendering; charts, maps, calculators and interactive diagrams use Open Generative UI. Invalid decisions raise an error, and provider failures are shown to the user.

## Get started

Clone the repository and enter the resulting auro-ui directory. The upstream README shows a differently named directory in this step.

```sh
git clone https://github.com/aurotrone/auro-ui.git
cd auro-ui
make setup
make dev
```

Open <http://localhost:3000> and enter both API keys under API keys in the chat header. Testing the connection and starting a chat or starter example makes live provider requests that may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/aurotrone/auro-ui/blob/8f865dc2aec185f079a67caeaef0f3bb1b02c740/README.md)
- Jev integration: [apps/agent/src/visualization_router.py](https://github.com/aurotrone/auro-ui/blob/8f865dc2aec185f079a67caeaef0f3bb1b02c740/apps/agent/src/visualization_router.py)

## Limits and data handling

Visualization and answers can vary between runs. User messages and conversation context go to the configured model providers. Keys entered in the browser remain in memory until refresh and pass through the application server. Sample figures are illustrative, and maps require network access.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit 8f865dc2aec1](https://github.com/aurotrone/auro-ui/tree/8f865dc2aec185f079a67caeaef0f3bb1b02c740). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
