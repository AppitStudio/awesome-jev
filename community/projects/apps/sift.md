# Sift by DarshGupta16

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted reader that scores X posts against a personal taste profile with Jev and publishes a curated daily brief.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/DarshGupta16/sift) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/DarshGupta16/sift](https://github.com/DarshGupta16/sift) — source repository; run from source. |
| Pricing and access | [Source repository](https://github.com/DarshGupta16/sift); self-hosting requires your own TypeSafe and language-model API access, plus an X account. Checked 2027-01-02. |
| Jev evidence | [packages/core/src/jev.ts](https://github.com/DarshGupta16/sift/blob/144d5864eb3f3c8e785604de7980337c18d10b69/packages/core/src/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [DarshGupta16](https://github.com/DarshGupta16). Independently curated. |
| Format | Web application |
| Platform and availability | Docker Compose; experimental single-user web application, self-hosted from source. |
| Jev's role | Jev scores post relevance, substance, threads, breaking news and watchlist rules; a separate OpenAI-compatible language model writes daily briefs. |
| Requirements | Docker and Docker Compose v2, about 2–4 GB free RAM, a TypeSafe AI API key, an OpenAI-compatible LLM endpoint and an X account. |
| License | [AGPL-3.0](https://github.com/DarshGupta16/sift/blob/144d5864eb3f3c8e785604de7980337c18d10b69/LICENSE) |

## When to use

- You want one curated daily reading session instead of repeatedly scrolling X.
- You want to track posts matching personal watchlist rules.

## How it works

A dedicated browser collects visible timeline posts without liking, posting or replying. The worker removes previously seen posts and uses the TypeSafe SDK to score new text. Stored probabilities let users change watchlist thresholds without rescoring. A separate model compiles the daily edition.

## Get started

Clone the repository and create the environment file:

```sh
git clone https://github.com/DarshGupta16/sift.git
cd sift
cp .env.example .env
```

Set the admin credentials and generate separate random values for SIFT_ENCRYPTION_KEY and WORKER_CONTROL_TOKEN, then run `docker compose up -d --build`. Open <http://localhost:3000> and complete onboarding. Connection tests, scoring and brief generation make live requests that may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/DarshGupta16/sift/blob/144d5864eb3f3c8e785604de7980337c18d10b69/README.md)
- Jev integration: [packages/core/src/jev.ts](https://github.com/DarshGupta16/sift/blob/144d5864eb3f3c8e785604de7980337c18d10b69/packages/core/src/jev.ts)

## Limits and data handling

Experimental personal tool. Automating a logged-in X session can lead to rate limits, captchas or account restrictions under X's terms. Post text and author details go to TypeSafe. The dashboard has no built-in user login; keep it on localhost or behind a private network or authenticated proxy.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit 144d5864eb3f](https://github.com/DarshGupta16/sift/tree/144d5864eb3f3c8e785604de7980337c18d10b69). Inspected the upstream README, LICENSE (AGPL-3.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
