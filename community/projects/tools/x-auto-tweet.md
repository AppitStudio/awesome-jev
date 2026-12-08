# x-auto-tweet by Dante4rt (a Go bot that drafts one daily X post on AI, crypto or meme coins and lets Jev gate it on grounding and clarity)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A Go bot that picks a trending topic once a day (Hacker News for AI and crypto, GeckoTerminal's six-hour Solana ranking for Pump.fun / PumpSwap meme-coin pools), writes a post from source data or drafts it with Gemini, and publishes it to X through Buffer (no X API credits needed). In AI mode, Jev answers two `noul` questions — does the post state only facts in the evidence, and is it clear on the first read? — and the post is only submitted if both clear the threshold (default 0.8); otherwise the bot skips the day. `--preview` prints a scored draft without posting.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dante4rt/x-auto-tweet) |
| Maintainer | [Dante4rt](https://github.com/dante4rt). Independently curated. |
| Format | Go bot (Docker / docker-compose) |
| Requirements | Go 1.25.6+ or Docker, a Buffer API key with a connected X account, and for AI mode a Gemini key plus a TypeSafe API key. |
| License | [MIT](https://github.com/dante4rt/x-auto-tweet/blob/46422ac5b07a6b59b644fd2e2a6a2538aee9a866/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`internal/scheduler/jev.go`](https://github.com/dante4rt/x-auto-tweet/blob/46422ac5b07a6b59b644fd2e2a6a2538aee9a866/internal/scheduler/jev.go) at the pinned commit. |

## When to use

- Builders running a small automated X account who want a cheap factual-grounding and clarity gate before anything publishes.
- Mismatch: brand accounts needing human approval; it publishes automatically once checks pass.

## How it works

`internal/scheduler/jev.go` posts to `https://api.typesafe.ai/v1/systemone` with model `jev-latest` and the `grounded` / `clear` questions; `internal/config/config.go` reads `TYPESAFE_API_KEY` and `JEV_MIN_SCORE` (default 0.8). Integration evidence: [`internal/scheduler/jev.go`](https://github.com/dante4rt/x-auto-tweet/blob/46422ac5b07a6b59b644fd2e2a6a2538aee9a866/internal/scheduler/jev.go).

## Get started

Copy the example env, add your Buffer (and optionally Gemini and TypeSafe) keys, preview a draft, then start the scheduler.

```sh
git clone https://github.com/dante4rt/x-auto-tweet && cd x-auto-tweet
cp .env.example .env   # BUFFER_API_KEY, BUFFER_HANDLE, GEMINI_API_KEY, TYPESAFE_API_KEY
go run ./cmd/bot --preview
go run ./cmd/bot
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Config example: [github.com/dante4rt/x-auto-tweet/blob/46422ac5b07a6b59b644fd2e2a6a2538aee9a866/config.example.yaml](https://github.com/dante4rt/x-auto-tweet/blob/46422ac5b07a6b59b644fd2e2a6a2538aee9a866/config.example.yaml)
- Scheduler: [github.com/dante4rt/x-auto-tweet/tree/46422ac5b07a6b59b644fd2e2a6a2538aee9a866/internal/scheduler](https://github.com/dante4rt/x-auto-tweet/tree/46422ac5b07a6b59b644fd2e2a6a2538aee9a866/internal/scheduler)

## Limits and data handling

Drafts and their source evidence go to TypeSafe in AI mode; Jev is optional (source-only mode skips it). Automated posting must follow X and Buffer rules, and meme-coin content is not financial advice.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 46422ac5b07a](https://github.com/dante4rt/x-auto-tweet/tree/46422ac5b07a6b59b644fd2e2a6a2538aee9a866). Inspected the README, LICENSE and `internal/scheduler/jev.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
