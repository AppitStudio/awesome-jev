# Storytelling with Jev by Avery Lee and team (a children's storybook that turns each typed page into a live 3D scene)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Type a page of a children's story and it becomes a live three.js scene where animated characters act it out. Jev makes the choices about what a scene shows: whether a page plays as written, then for each step who acts, where, doing what, how they move, and the place, time of day, weather and light, asked in up to four typed rounds. A small LLM only splits pages into steps and counts things, and code turns the answers into 3D. Includes voice input, saved stories and a readings panel with per-step cost.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yoonoolee/storytelling-with-jev) |
| Maintainer | [Avery Lee (yoonoolee)](https://github.com/yoonoolee) with Ethan Waikin Diec, Pablo Davila Herrero, Rishbha Jain and Yu-Ching Lai. Independently curated. |
| Format | Node.js server + three.js browser app |
| Requirements | Node 22.12+; a TypeSafe API key (the README estimates about $0.001 per step); optional free NVIDIA-hosted LLM key, OpenAI key for voice and Langfuse keys for tracing. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/jev.js`](https://github.com/yoonoolee/storytelling-with-jev/blob/49e58754a2018712c1103e8b099bfb66adf0fc2f/server/jev.js) at the pinned commit. |

## When to use

- Seeing typed decisions drive a generative scene: Jev picks cast, setting, motion and camera from fixed lists instead of writing a scene description.
- Mismatch: long-form text generation, or deployments that need a licensed codebase.

## How it works

`server/jev.js` posts typed choice/score/noul questions to `https://api.typesafe.ai/v1/systemone` (`jev-latest`) and validates every answer; `server/scene-decision.js` builds the rounds of scene questions and turns the answers into a plan. Integration evidence: [`server/jev.js`](https://github.com/yoonoolee/storytelling-with-jev/blob/49e58754a2018712c1103e8b099bfb66adf0fc2f/server/jev.js).

## Get started

Install, copy `.env.example` to `.env` with your keys, start the server and open it in a browser.

```sh
git clone https://github.com/yoonoolee/storytelling-with-jev.git && cd storytelling-with-jev
npm ci && cp .env.example .env   # TYPESAFE_API_KEY=...
npm start   # http://127.0.0.1:4173
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/yoonoolee/storytelling-with-jev/blob/49e58754a2018712c1103e8b099bfb66adf0fc2f/docs/HOW-IT-WORKS.md](https://github.com/yoonoolee/storytelling-with-jev/blob/49e58754a2018712c1103e8b099bfb66adf0fc2f/docs/HOW-IT-WORKS.md)
- Demo notes: [github.com/yoonoolee/storytelling-with-jev/blob/49e58754a2018712c1103e8b099bfb66adf0fc2f/docs/DEMO.md](https://github.com/yoonoolee/storytelling-with-jev/blob/49e58754a2018712c1103e8b099bfb66adf0fc2f/docs/DEMO.md)
- Hosted version (linked from the README): [fun-with-3d-buildings-navigation.vercel.app](https://fun-with-3d-buildings-navigation.vercel.app)

## Limits and data handling

No licence file on the reviewed commit (`package.json` says ISC, but no licence text is published), so reuse terms are unclear. Story text goes to TypeSafe and, if configured, the splitting LLM, OpenAI (voice) and Langfuse (traces). Stories are saved only in the browser. The README links a hosted version; it was not tested here.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 49e58754a201](https://github.com/yoonoolee/storytelling-with-jev/tree/49e58754a2018712c1103e8b099bfb66adf0fc2f). Inspected the README, the repository root (no licence file) and `server/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
