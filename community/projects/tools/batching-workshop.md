# Batch your questions by Rhys Lindmark (a 5-minute Jev workshop: triage an inbox with one call per question, then one call per email)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A short hands-on workshop for coding agents or people. Eight made-up emails are triaged by asking Jev questions (spam? outage? billing? refund?), first one question per call and then all questions in one call per email, with extra tags and a 1-to-100-question run to show that more questions in the same call cost almost no time. Every call is recorded, so the levels replay at their recorded speed without a key. The author's recorded run with `jev-1.14.0` routes all emails the same way, at 2.81 s for 37 calls versus 0.75 s for 8 batched calls.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Rhys-Lindmark/batching-workshop) |
| Maintainer | [Rhys Lindmark](https://github.com/Rhys-Lindmark). Independently curated. |
| Format | Node.js workshop (JavaScript) |
| Requirements | Git and Node.js 22+. No key is needed to replay the recordings; any edit that changes a request calls Jev live with `TYPESAFE_API_KEY` (model `jev-1.14.0`). |
| License | [MIT](https://github.com/Rhys-Lindmark/batching-workshop/blob/4aeacd82e36a6d2446697440bec0d1ca7381be2e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.js`](https://github.com/Rhys-Lindmark/batching-workshop/blob/4aeacd82e36a6d2446697440bec0d1ca7381be2e/src/jev.js) at the pinned commit. |

## When to use

- Learning why a Jev integration should send every question about the same state in one call.
- Mismatch: a production triage system; the emails and routing are toy fixtures.

## How it works

`src/jev.js` posts `{model, state, questions}` to `https://api.typesafe.ai/v1/systemone`, files each response under a hash of the exact request in `recordings/`, and replays it in `auto` or `replay` mode. The triage function in `src/inbox.js` stays the same at every level; only how it gets answers changes. Integration evidence: [`src/jev.js`](https://github.com/Rhys-Lindmark/batching-workshop/blob/4aeacd82e36a6d2446697440bec0d1ca7381be2e/src/jev.js).

## Get started

Clone the workshop and run it with the recordings, or point a coding agent at the repository and its `AGENTS.md`.

```sh
git clone https://github.com/Rhys-Lindmark/batching-workshop.git
cd batching-workshop
npm run doctor
npm run triage
npm run many
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Starter: [github.com/Rhys-Lindmark/batching-workshop/blob/4aeacd82e36a6d2446697440bec0d1ca7381be2e/starter/triage.js](https://github.com/Rhys-Lindmark/batching-workshop/blob/4aeacd82e36a6d2446697440bec0d1ca7381be2e/starter/triage.js)
- Solutions: [github.com/Rhys-Lindmark/batching-workshop/tree/4aeacd82e36a6d2446697440bec0d1ca7381be2e/solutions](https://github.com/Rhys-Lindmark/batching-workshop/tree/4aeacd82e36a6d2446697440bec0d1ca7381be2e/solutions)
- Agent instructions: [github.com/Rhys-Lindmark/batching-workshop/blob/4aeacd82e36a6d2446697440bec0d1ca7381be2e/AGENTS.md](https://github.com/Rhys-Lindmark/batching-workshop/blob/4aeacd82e36a6d2446697440bec0d1ca7381be2e/AGENTS.md)

## Limits and data handling

Timings and costs are the author's single recorded run from a laptop; replays reproduce that timing rather than measuring yours. Live mode sends the sample emails to TypeSafe. The emails are made up.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 4aeacd82e36a](https://github.com/Rhys-Lindmark/batching-workshop/tree/4aeacd82e36a6d2446697440bec0d1ca7381be2e). Inspected the README, LICENSE and `src/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
