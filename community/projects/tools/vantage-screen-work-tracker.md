# Vantage (screen-work-tracker)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Windows-oriented Electron tracker that captures one screen frame per interval, has Jev classify the kind of work shown against an editable rubric, and estimates the daily TypeSafe cost.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Sarvesh-Kesharwani/screen-work-tracker) |
| Maintainer | [Sarvesh-Kesharwani](https://github.com/Sarvesh-Kesharwani). Independently curated. |
| Format | Electron desktop app (no license file) |
| Requirements | Node.js, Electron and `TYPESAFE_API_KEY`. |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`main.js`](https://github.com/Sarvesh-Kesharwani/screen-work-tracker/blob/cc02821549472ea4dda2bb32a7c348f2e7a5a84a/main.js) at the pinned commit. |

## When to use

- You want an example of Jev classifying screenshots against a user-editable category rubric.
- You want a pattern for keeping the API key in Electron's main process, away from page scripts.

## How it works

The main process resizes a screenshot to a TypeSafe-safe JPEG and calls `jev-1.16.0` through the official `@typesafe-ai/sdk` (`main.js`), with a code-side guard for low-confidence picks and a cost estimate from live token usage. Integration evidence: [`main.js`](https://github.com/Sarvesh-Kesharwani/screen-work-tracker/blob/cc02821549472ea4dda2bb32a7c348f2e7a5a84a/main.js).

## Get started

Install dependencies, set `TYPESAFE_API_KEY` in your user environment, and start the Electron app.

```sh
git clone https://github.com/Sarvesh-Kesharwani/screen-work-tracker.git
cd screen-work-tracker
npm install
npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/Sarvesh-Kesharwani/screen-work-tracker/blob/cc02821549472ea4dda2bb32a7c348f2e7a5a84a/main.js](https://github.com/Sarvesh-Kesharwani/screen-work-tracker/blob/cc02821549472ea4dda2bb32a7c348f2e7a5a84a/main.js)
- Project README: [github.com/Sarvesh-Kesharwani/screen-work-tracker/blob/cc02821549472ea4dda2bb32a7c348f2e7a5a84a/README.md](https://github.com/Sarvesh-Kesharwani/screen-work-tracker/blob/cc02821549472ea4dda2bb32a7c348f2e7a5a84a/README.md)

## Limits and data handling

No license file, so no open-source license is granted. One screenshot per interval is sent to TypeSafe, which can include sensitive on-screen content, and the README documents the TypeSafe image-danger-zone header. Billed per frame.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit cc0282154947](https://github.com/Sarvesh-Kesharwani/screen-work-tracker/tree/cc02821549472ea4dda2bb32a7c348f2e7a5a84a). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
