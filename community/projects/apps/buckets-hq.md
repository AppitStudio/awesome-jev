# Buckets HQ

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Local-first Mac studio for planning NBA coverage and drafting Instagram posts, using Jev to filter news, check citations and grade drafts before human approval.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nicolas-found42/buckets-hq) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/nicolas-found42/buckets-hq](https://github.com/nicolas-found42/buckets-hq) — source repository; run from source. |
| Pricing and access | No app purchase fee is documented; no license file, so reuse terms are unverified. The news wire works without a key. Jev features need OPENROUTER_API_KEY and may incur [provider charges](https://openrouter.ai/pricing); writing drafts uses Claude or Codex. Checked 2026-12-31. |
| Jev evidence | [lib/jev.mjs](https://github.com/nicolas-found42/buckets-hq/blob/cca99a01311b7ceb196008053cf00dd7b8b70b0d/lib/jev.mjs), [lib/jev-prompts.mjs](https://github.com/nicolas-found42/buckets-hq/blob/cca99a01311b7ceb196008053cf00dd7b8b70b0d/lib/jev-prompts.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [nicolas-found42](https://github.com/nicolas-found42). Independently curated. |
| Format | macOS app (Node.js) |
| Platform and availability | macOS 15 or later, built from source; also available as a local browser dashboard. |
| Jev's role | When an OpenRouter key is configured, Jev 1.16 sorts NBA headlines, assesses speakers and tone, checks citations and grades drafts against editorial rubrics. |
| Requirements | macOS 15+; Node.js 24; Xcode Command Line Tools; Google Chrome, ffmpeg and cwebp for slide exports; optional OpenRouter key. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You produce sports coverage from public news and want automated editorial checks.
- You want to study a multi-stage editorial pipeline that keeps final approval with a person.

## How it works

The app collects public NBA news and asks Jev which headlines describe concrete developments. Uncertain stories keep their rule-based labels. During drafting, Jev grades pitches, citations and exported slide text, and the writer can revise within a usage budget. A positive grade never approves or schedules a post. Invalid or missing Jev answers raise an error.

## Get started

```sh
git clone https://github.com/nicolas-found42/buckets-hq.git
cd buckets-hq
cp -n config.example.json config.json
mkdir -p data ideas posts photos footage/clips research
```

Edit the handle and timezone in config.json, put any credentials in .env, and open Open Dashboard.command. The first launch builds the app and installs it in Applications.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/nicolas-found42/buckets-hq/blob/cca99a01311b7ceb196008053cf00dd7b8b70b0d/README.md)
- Jev integration: [lib/jev.mjs](https://github.com/nicolas-found42/buckets-hq/blob/cca99a01311b7ceb196008053cf00dd7b8b70b0d/lib/jev.mjs)
- Jev integration: [lib/jev-prompts.mjs](https://github.com/nicolas-found42/buckets-hq/blob/cca99a01311b7ceb196008053cf00dd7b8b70b0d/lib/jev-prompts.mjs)

## Limits and data handling

This is a specialized tool for an NBA Instagram account. Its startup screen does not restrict access. Notes and selected public basketball records go to the chosen writer and to Jev through OpenRouter; if OpenRouter credits run out and OpenCode is configured, some requests fall back to OpenCode. Approved posts still publish when the window is closed until the app is quit.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit cca99a01311b](https://github.com/nicolas-found42/buckets-hq/tree/cca99a01311b7ceb196008053cf00dd7b8b70b0d). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
