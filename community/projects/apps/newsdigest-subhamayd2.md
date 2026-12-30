# News Digest

[All projects](../README.md) · [Web apps](README.md#web-apps)

Personalized mobile-first news reader whose Appwrite pipeline classifies stories with Jev before summarizing them with Gemini.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/subhamayd2/newsdigest) |
| Tags | `Source unverified` · `Pricing unverified` |
| Product homepage | [Hosted News Digest](https://newsdigest-6b336856.appwrite.network) — also runnable from source. |
| Pricing and access | No app purchase fee is documented; no license file, so reuse terms are unverified. The [hosted site](https://newsdigest-6b336856.appwrite.network) uses accounts for personalized feeds; its hosted pricing was not verified. Self-hosting requires Appwrite and an OpenRouter key, which may incur hosting and [inference charges](https://openrouter.ai/pricing). Checked 2026-12-30. |
| Jev evidence | [functions/process-stories/src/llm/jev.ts](https://github.com/subhamayd2/newsdigest/blob/f5e81122ddea9c524bc8caf21e78b7f974abd86f/functions/process-stories/src/llm/jev.ts), [functions/process-stories/src/main.ts](https://github.com/subhamayd2/newsdigest/blob/f5e81122ddea9c524bc8caf21e78b7f974abd86f/functions/process-stories/src/main.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [subhamayd2](https://github.com/subhamayd2). Independently curated. |
| Format | Web app (Next.js, TypeScript, Appwrite), no license file |
| Platform and availability | Web browser on mobile or desktop; hosted site or self-hosted build from source. Early-stage. |
| Jev's role | Jev 1.16, called through OpenRouter's Decisions API, classifies each story into the site's topic taxonomy; low-confidence or invalid choices fall back to the source's default subtopic. |
| Requirements | Node.js 20.18+; an Appwrite project with TablesDB; an OpenRouter API key stored in the server-side processing function. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to see a complete personalized news pipeline built around typed classification.
- You want a self-hostable reader that separates topic classification from summarization.

## How it works

An ingestion function collects feeds, and a processing function extracts article text. Jev classifies each story, Gemini writes a short summary, and the pipeline publishes only stories that pass validation. Readers choose topics and subtopics and can save stories.

## Get started

For a local setup, install dependencies and configure Appwrite values in .env.local:

```sh
git clone https://github.com/subhamayd2/newsdigest.git
cd newsdigest
npm install
cp .env.example .env.local
npm run check:env
```

Follow the README to create the Appwrite schema, seed topics and sources, deploy the functions and run npm run dev.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/subhamayd2/newsdigest/blob/f5e81122ddea9c524bc8caf21e78b7f974abd86f/README.md)
- Jev integration: [functions/process-stories/src/llm/jev.ts](https://github.com/subhamayd2/newsdigest/blob/f5e81122ddea9c524bc8caf21e78b7f974abd86f/functions/process-stories/src/llm/jev.ts)
- Jev integration: [functions/process-stories/src/main.ts](https://github.com/subhamayd2/newsdigest/blob/f5e81122ddea9c524bc8caf21e78b7f974abd86f/functions/process-stories/src/main.ts)

## Limits and data handling

Article text is processed through OpenRouter for classification and summarization. Self-hosting requires several Appwrite services and privileged setup keys that must remain server-side. The author lists further hardening and manual mobile checks as remaining work.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit f5e81122ddea](https://github.com/subhamayd2/newsdigest/tree/f5e81122ddea9c524bc8caf21e78b7f974abd86f). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
