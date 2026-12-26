# Say What?

[All projects](../README.md) · [Web apps](README.md#web-apps)

Voice game for English learners where your sentence comes true exactly as you said it; Jev picks from fixed answer lists about the sentence, and code turns the answers into a picture and a line.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/VaarunSinha/say-what) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [github.com/VaarunSinha/say-what](https://github.com/VaarunSinha/say-what) — source repository; run from source. |
| Pricing and access | Free source build, but there is no LICENSE file, so reuse terms are unverified. Needs your own TypeSafe key for grading. Checked 2026-12-26. |
| Jev evidence | [src/decide.js](https://github.com/VaarunSinha/say-what/blob/b864268d96cbbb03bf3cb0a5706d3d72b998b9f9/src/decide.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [VaarunSinha](https://github.com/VaarunSinha). Independently curated. |
| Format | Local web app (Node.js) with optional local speech recognition |
| Platform and availability | Local web app (browser) run from source; speech recognition uses a local faster-whisper server, or type instead. |
| Jev's role | Jev answers a few multiple-choice questions about the learner's sentence. Before a sentence is called wrong, it is asked again with the choices reversed, and code picks a pre-written picture, banner and line. |
| Requirements | Node.js; a TypeSafe API key; optional Python with faster-whisper for voice input. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want a playful English-learning game where small wording changes change the outcome.
- You want an example of Jev choosing from fixed lists while code writes nothing new.

## How it works

The page transcribes speech (or takes typed text). Jev judges the sentence against fixed choices, and plain code maps the answers to pre-written scenes, so the model never writes text the player sees.

## Get started

```sh
npm install
npm run dev   # open http://localhost:8787
```

Sentences are sent to TypeSafe for grading. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/VaarunSinha/say-what/blob/b864268d96cbbb03bf3cb0a5706d3d72b998b9f9/README.md)
- Jev integration: [src/decide.js](https://github.com/VaarunSinha/say-what/blob/b864268d96cbbb03bf3cb0a5706d3d72b998b9f9/src/decide.js)

## Limits and data handling

No LICENSE file. The author describes it as built for Praktika.ai as a fun contribution, independent and not affiliated with Praktika. Audio and IP addresses are not stored, per the README.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit b864268d96cb](https://github.com/VaarunSinha/say-what/tree/b864268d96cbbb03bf3cb0a5706d3d72b998b9f9). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
