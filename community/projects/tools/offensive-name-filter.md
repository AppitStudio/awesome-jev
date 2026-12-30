# offensive-name-filter

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Server-side JavaScript library that uses Jev to score user-provided names for offensive content and separates mild humor from severe abuse.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/josefaidt/offensive-name-filter) |
| Maintainer | [josefaidt](https://github.com/josefaidt). Independently curated. |
| Format | JavaScript/TypeScript library (Node.js, Bun, Cloudflare Workers) |
| Requirements | Node.js, Bun or Cloudflare Workers; a server-side TypeSafe API key. |
| License | [MIT](https://github.com/josefaidt/offensive-name-filter/blob/207acfec1d87f9aade4976824541c3f5ac7e7d95/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/jev.ts](https://github.com/josefaidt/offensive-name-filter/blob/207acfec1d87f9aade4976824541c3f5ac7e7d95/src/jev.ts) at the pinned commit. |

## When to use

- You need to moderate display names for users, teams or projects on the server.
- You want to combine a deterministic word list with a contextual moderation decision.

## How it works

An optional local word list runs first. Jev then answers two yes/no questions with model jev-1.16.0: whether the display name would offend strangers and whether it is severe. Code compares the answers with configurable thresholds. Transient failures are retried up to twice within a timeout; if Jev gives no valid scores, the library returns an unchecked verdict and allows the name. Integration evidence: [src/jev.ts](https://github.com/josefaidt/offensive-name-filter/blob/207acfec1d87f9aade4976824541c3f5ac7e7d95/src/jev.ts) at the pinned commit.

## Get started

Install and set the key on your server:

```sh
npm add offensive-name-filter
export TYPESAFE_API_KEY=...
```

Then check a name:

```ts
import { createNameCheck } from "offensive-name-filter"
const checkName = createNameCheck()
const verdict = await checkName("example team name")
```

By default both mild and severe names are refused; pass refuse: "severe" to allow mild ones. Live checks may incur TypeSafe charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/josefaidt/offensive-name-filter/blob/207acfec1d87f9aade4976824541c3f5ac7e7d95/README.md)
- examples/name-check-service/README.md: [examples/name-check-service/README.md](https://github.com/josefaidt/offensive-name-filter/blob/207acfec1d87f9aade4976824541c3f5ac7e7d95/examples/name-check-service/README.md)
- Jev integration: [src/jev.ts](https://github.com/josefaidt/offensive-name-filter/blob/207acfec1d87f9aade4976824541c3f5ac7e7d95/src/jev.ts)

## Limits and data handling

Fails open when TypeSafe is unavailable, so recheck names marked unchecked instead of storing that verdict. The author reports that some harmless names and puns are misclassified; alwaysAllow accepts specific names. Each check sends the name and two questions to TypeSafe.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 207acfec1d87](https://github.com/josefaidt/offensive-name-filter/tree/207acfec1d87f9aade4976824541c3f5ac7e7d95). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
