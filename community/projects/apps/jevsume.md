# jevsume (Pro-sume, ATS-friendly resume review with Jev)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hosted resume reviewer that extracts resume text in the browser, asks TypeSafe Jev typed questions in a Cloudflare Worker, and composes a JevScore with findings, either for a general review or against a job description.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/unownone/jevsume) |
| Tags | `Source unverified` · `Free` |
| Product homepage | [resume.ikr.one](https://resume.ikr.one/) — hosted studio, branded Pro-sume. |
| Pricing and access | Hosted studio and hosted MCP endpoint (`/mcp`) need no account or API key and share an IP rate limit of 10 requests per minute; no pricing page or paid tier was found, checked **2026-12-24**. The local `npx` MCP server uses your own `TYPESAFE_API_KEY`, billed by TypeSafe. |
| Jev evidence | Inspected [`packages/jev/http.ts`](https://github.com/unownone/jevsume/blob/afa9267e010661ec76e602d07c0e8ff0895df92c/packages/jev/http.ts) (posts to `https://api.typesafe.ai/v1/systemone`) and [`docs/architecture-jev.md`](https://github.com/unownone/jevsume/blob/afa9267e010661ec76e602d07c0e8ff0895df92c/docs/architecture-jev.md). Source inspected; live reviews not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. **No LICENSE file at the reviewed commit**, so the source is publicly readable but its reuse terms are unverified; do not assume open-source terms. |
| Maintainer | [unownone](https://github.com/unownone). Independently curated. |
| Format | Web app (React + Vite SPA and Hono API on Cloudflare Workers, with D1/KV) plus an MCP server |
| Platform and availability | Any modern browser via the hosted studio; self-hosting on Cloudflare Workers from source. |
| Jev's role | Jev answers typed questions about the resume (wording, conciseness, structure, metrics, ATS parseability, and fit to a job persona); Worker code composes the JevScore and UI copy. Jev does not generate prose. |
| Requirements | Nothing for the hosted studio. Self-hosting: pnpm, a Cloudflare account, and `TYPESAFE_API_KEY` (without it the Worker uses a deterministic mock). |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |

## When to use

- You want an ATS-style resume review with typed scores and findings rather than free-form critique.
- You want to score one resume against a specific job description or a stored job lens.
- You want the same review from an MCP client, hosted or with your own TypeSafe key.

## How it works

The browser extracts resume text the way a parser would and sends it to the Worker. The Worker builds typed Jev questions (general review, persona build, and job review) and posts them to `https://api.typesafe.ai/v1/systemone` (`packages/jev/http.ts`). Jev returns scores, verdicts and probabilities; Worker code weights them into a composite JevScore (`packages/jev/score.ts`) and turns them into UI copy. Each evaluation stores the resume, input state, questions, and raw and transformed output in D1.

## Get started

Open [resume.ikr.one](https://resume.ikr.one/) and upload a resume, or run a source build:

```sh
git clone https://github.com/unownone/jevsume.git
cd jevsume
pnpm install
cp .dev.vars.example .dev.vars
# optional live Jev: put TYPESAFE_API_KEY=... in .dev.vars
pnpm dev
```

Without `TYPESAFE_API_KEY` the local Worker uses a deterministic mock. Live reviews send resume text to TypeSafe and may incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted studio: [resume.ikr.one](https://resume.ikr.one/)
- MCP and agents page: [resume.ikr.one/agents](https://resume.ikr.one/agents)
- Jev module design: [docs/architecture-jev.md](https://github.com/unownone/jevsume/blob/afa9267e010661ec76e602d07c0e8ff0895df92c/docs/architecture-jev.md)

## Limits and data handling

Resume text (and job descriptions for per-job reviews) is sent to TypeSafe through the hosted Worker, and evaluation runs are stored in D1, so avoid uploading resumes you do not want retained. The hosted endpoints are rate limited per IP and currently unauthenticated. Scores are model judgments, not guarantees of ATS outcomes. The site title uses the name Pro-sume while the repository is jevsume.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit afa9267e0106](https://github.com/unownone/jevsume/tree/afa9267e010661ec76e602d07c0e8ff0895df92c). Inspected the README, `docs/architecture-jev.md`, `packages/jev/http.ts`, and the repository file list (no LICENSE file), and confirmed the hosted studio responds. Live reviews and the MCP endpoints were not exercised on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
