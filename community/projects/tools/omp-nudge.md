# omp-nudge

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Oh My Pi extension that gives an agent one more turn when it announces its next step and stops; TypeSafe Jev decides whether the final message describes unfinished work.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/SnakeO/omp-nudge) |
| Maintainer | [SnakeO](https://github.com/SnakeO). Independently curated. |
| Format | Oh My Pi extension, single JavaScript file (no LICENSE file) |
| Requirements | Oh My Pi (tested on 19.8.4 with Bun) and a TypeSafe API key. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [index.js](https://github.com/SnakeO/omp-nudge/blob/5111825215eb83f54cf7526f12df3a8e3427a1be/index.js) at the pinned commit. |

## When to use

- You use Oh My Pi and agents sometimes stop after saying what they will do next.
- You want a small example of Jev gating an automatic continuation.

## How it works

On session_stop, after skipping cancellations, pending work and questions, the extension sends up to the last 200 characters of the final assistant message to `https://api.typesafe.ai/v1/systemone`; only a nudge choice with probability at least 0.90 triggers one native continuation. Integration evidence: [index.js](https://github.com/SnakeO/omp-nudge/blob/5111825215eb83f54cf7526f12df3a8e3427a1be/index.js) at the pinned commit.

## Get started

```sh
git clone https://github.com/SnakeO/omp-nudge.git
cd omp-nudge
omp install .
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/SnakeO/omp-nudge/blob/5111825215eb83f54cf7526f12df3a8e3427a1be/README.md)
- Jev integration: [index.js](https://github.com/SnakeO/omp-nudge/blob/5111825215eb83f54cf7526f12df3a8e3427a1be/index.js)

## Limits and data handling

No LICENSE file, so reuse terms are unverified. The tail of the final assistant message goes to TypeSafe, and each eligible stop can incur a request. It only reads the end of the message, so it can miss or misread unfinished steps.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit 5111825215eb](https://github.com/SnakeO/omp-nudge/tree/5111825215eb83f54cf7526f12df3a8e3427a1be). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
