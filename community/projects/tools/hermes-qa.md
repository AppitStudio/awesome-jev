# Hermes QA

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Turns merged Hermes Desktop changes into reusable Playwright tests, with Jev selecting changes and navigating the application.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AndresCarreonDiaz/hermes-qa) |
| Maintainer | [AndresCarreonDiaz](https://github.com/AndresCarreonDiaz). Independently curated. |
| Format | TypeScript and Playwright testing pipeline |
| Requirements | Linux, current and older builds of Hermes Desktop, TYPESAFE_API_KEY, GitHub access for pull requests, and a writing model such as Claude Code. |
| License | [MIT](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [jev.ts](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/jev.ts), [explore.ts](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/explore.ts) at the pinned commit. |

## When to use

- You maintain or test Hermes Desktop.
- You want to see how Jev can generate deterministic UI regression tests from merged changes.

## How it works

Jev (jev-1.16.0) decides which merged pull requests affect the visible interface. A writing model drafts a plan, and Jev then selects predefined test actions from the accessibility view. The pipeline compares old and new builds and keeps a test only after repeated checks; saved tests replay without AI. Integration evidence: [jev.ts](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/jev.ts), [explore.ts](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/explore.ts) at the pinned commit.

## Get started

Copy this repository into apps/desktop/e2e/explore in a Hermes checkout, and build both the new and an older Hermes checkout as described upstream. In the new checkout:

```sh
export HERMES_E2E_PYTHON=$__HERMES_TEST_PYTHON
export EXPLORE_OLD=/path/to/older/hermes
cd apps/desktop
node e2e/explore/plans.ts 181311
node e2e/explore/watch.ts
```

Set TYPESAFE_API_KEY before running; pull-request text and application views are sent to TypeSafe and model calls may incur charges. Use a commit range instead of a single pull request to attribute a test to its change.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/README.md)
- plans/pr-176096.md: [plans/pr-176096.md](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/plans/pr-176096.md)
- watch.ts: [watch.ts](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/watch.ts)
- Jev integration: [jev.ts](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/jev.ts)
- Jev integration: [explore.ts](https://github.com/AndresCarreonDiaz/hermes-qa/blob/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a/explore.ts)

## Limits and data handling

Specific to Hermes Desktop and independent of Nous Research. Plans derive from untrusted pull-request text, so upstream recommends reviewing them or using a virtual machine. The accessibility view does not capture colors, sizes or positions.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit a3dc5c32b0f3](https://github.com/AndresCarreonDiaz/hermes-qa/tree/a3dc5c32b0f35ca04950e14a6a1c66d126e34f2a). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
