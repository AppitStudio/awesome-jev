# JevRef by Flowwweb (a budgeted Node.js referee that settles game answers and other decisions locally and asks Jev only for eligible misses)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An importable Node.js referee for decisions that are usually cheap to settle locally but sometimes need judgment, such as whether "adjustable spanner" counts as the answer "adjustable wrench" in a game. Exact rules, answer banks and maintainer corrections never call Jev; an eligible miss gets one typed Jev request with no automatic retries, and learned verdicts are stored in a scoped, expiring ledger (in memory or SQLite) where first-party corrections override model decisions. Per-seat, per-round and daily spend limits are built in. Alpha (`0.1.0-alpha.4`).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/flowwweb/jevref) |
| Maintainer | [Flowwweb](https://github.com/flowwweb). Independently curated. |
| Format | Node.js library (ES modules, Node 22+) |
| Requirements | Node.js 22+, a TypeSafe key and a pinned model ID (`JEV_MODEL`), and an HMAC key for verdict digests; SQLite optional. |
| License | [MIT](https://github.com/flowwweb/jevref/blob/447f6e88585f1f10fb5916cf965cbffe86d16286/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev-provider.mjs`](https://github.com/flowwweb/jevref/blob/447f6e88585f1f10fb5916cf965cbffe86d16286/jev-provider.mjs) at the pinned commit. |

## When to use

- Game servers and apps that check free-text answers or similar decisions and want local rules first, with a bounded, logged Jev fallback.
- Mismatch: open-ended grading or anything that needs generated explanations; unresolved is the default when evidence is insufficient.

## How it works

`jev-provider.mjs` (`createJevJudge`) posts one typed question to `https://api.typesafe.ai/v1/systemone` with a 500 ms default timeout; `core.mjs` routes local matches first and only sends misses that pass the policy and budget checks. Integration evidence: [`jev-provider.mjs`](https://github.com/flowwweb/jevref/blob/447f6e88585f1f10fb5916cf965cbffe86d16286/jev-provider.mjs).

## Get started

Install from the repository and wire a referee as in the README example.

```sh
npm install github:flowwweb/jevref
export TYPESAFE_API_KEY=... JEV_MODEL=... JEVREF_HMAC_KEY=...
npm test   # in a source checkout; uses fixtures and a simulated Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README example: [github.com/flowwweb/jevref/blob/447f6e88585f1f10fb5916cf965cbffe86d16286/README.md](https://github.com/flowwweb/jevref/blob/447f6e88585f1f10fb5916cf965cbffe86d16286/README.md)
- Design and rollout checklist: [github.com/flowwweb/jevref/blob/447f6e88585f1f10fb5916cf965cbffe86d16286/DESIGN.md](https://github.com/flowwweb/jevref/blob/447f6e88585f1f10fb5916cf965cbffe86d16286/DESIGN.md)

## Limits and data handling

Only the policy question, rule and guess for an eligible miss are sent to TypeSafe; the project chooses and sanitizes the payload. SQLite is meant for one server; distributed deployments need a shared transactional ledger. Tests use a simulated Jev response, not a report on real accuracy. Not published to npm at review time.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 447f6e88585f](https://github.com/flowwweb/jevref/tree/447f6e88585f1f10fb5916cf965cbffe86d16286). Inspected the README, LICENSE and `jev-provider.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
