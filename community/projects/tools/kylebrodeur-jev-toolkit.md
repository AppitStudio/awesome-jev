# jev-toolkit by Kyle Brodeur (confidence gating and 1Password key resolution on top of the official TypeSafe JS SDK)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Small ESM add-on for `@typesafe-ai/sdk` that covers what the SDK leaves out: `verdict(answer)` and `partition(response.answers)` sort Jev answers into accept, review or reject by confidence, and `loadKey` resolves the TypeSafe key from a 1Password reference or the environment and reports where it came from. It ships a smoke-test template, an agent skill and a numbered quickstart, and deliberately does not wrap the SDK's own builders or client. Installed as a git dependency pinned by tag. Not the same as the listed Wrenik Jev-toolkit-usage.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kylebrodeur/jev-toolkit) |
| Maintainer | [Kyle Brodeur](https://github.com/kylebrodeur). Independently curated. |
| Format | JavaScript ESM library with JSDoc (no build step) |
| Requirements | Node.js with pnpm; `@typesafe-ai/sdk` 0.7.0; a TypeSafe API key (optionally in 1Password). |
| License | [Apache-2.0](https://github.com/kylebrodeur/jev-toolkit/blob/f713113505115951f03f093d73ee6b70866a5e02/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`gating.js`](https://github.com/kylebrodeur/jev-toolkit/blob/f713113505115951f03f093d73ee6b70866a5e02/gating.js) at the pinned commit. |

## When to use

- JavaScript projects already using the TypeSafe SDK that want consistent confidence thresholds and safer key loading.
- Mismatch: a replacement for the SDK; it only adds gating and key resolution.

## How it works

`gating.js` reads the confidence and Noul fields of each answer in a System One response and returns gate verdicts; `templates/smoke.template.mjs` makes a live Jev call through the SDK to check the wiring. Integration evidence: [`gating.js`](https://github.com/kylebrodeur/jev-toolkit/blob/f713113505115951f03f093d73ee6b70866a5e02/gating.js).

## Get started

Add the SDK and the toolkit, resolve the key at startup, then gate answers.

```sh
pnpm add @typesafe-ai/sdk@0.7.0
pnpm add -D github:kylebrodeur/jev-toolkit#v0.2.1
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Gating example: [github.com/kylebrodeur/jev-toolkit/blob/main/examples/jev-gating/jev-gating.md](https://github.com/kylebrodeur/jev-toolkit/blob/main/examples/jev-gating/jev-gating.md)

## Limits and data handling

The toolkit itself sends nothing; your SDK calls send state to TypeSafe.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit f71311350511](https://github.com/kylebrodeur/jev-toolkit/tree/f713113505115951f03f093d73ee6b70866a5e02). Inspected the README, LICENSE and `gating.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
