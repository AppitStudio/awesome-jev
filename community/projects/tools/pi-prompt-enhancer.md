# pi-prompt-enhancer

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Real-time `pi` coding-agent extension (Japanese README) that rates draft prompts with TypeSafe Jev and highlights missing details such as goals, constraints, output format, or acceptance criteria.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/HikaruEgashira/pi-prompt-enhancer) |
| Maintainer | [HikaruEgashira](https://github.com/HikaruEgashira). Independently curated. |
| Format | TypeScript pi coding-agent extension (Japanese docs, MIT) |
| Requirements | The `pi` coding agent, Node.js/pnpm, and a TypeSafe API key (`TYPESAFE_API_KEY`). |
| License | [MIT](https://github.com/HikaruEgashira/pi-prompt-enhancer/blob/656f4874b6917a2160a04c527ab5345f67a42b42/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/HikaruEgashira/pi-prompt-enhancer/blob/656f4874b6917a2160a04c527ab5345f67a42b42/src/jev.ts) at the pinned commit. |

## When to use

- You use the `pi` coding agent and want immediate feedback on missing prompt context (goal, background, constraints, output format, completion criteria) as you type.
- You want a small TypeScript example calling `https://api.typesafe.ai/v1/systemone` from an editor/agent extension.

## How it works

As you compose a prompt in `pi`, the extension calls TypeSafe Jev (`src/jev.ts` hitting `api.typesafe.ai/v1/systemone`) to classify the prompt and score completeness, displaying a compact score (0–100, grade A–D) and listing missing fields. Integration evidence: [`src/jev.ts`](https://github.com/HikaruEgashira/pi-prompt-enhancer/blob/656f4874b6917a2160a04c527ab5345f67a42b42/src/jev.ts).

## Get started

```sh
git clone https://github.com/HikaruEgashira/pi-prompt-enhancer.git
cd pi-prompt-enhancer
pnpm install
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/HikaruEgashira/pi-prompt-enhancer/blob/656f4874b6917a2160a04c527ab5345f67a42b42/src/jev.ts](https://github.com/HikaruEgashira/pi-prompt-enhancer/blob/656f4874b6917a2160a04c527ab5345f67a42b42/src/jev.ts)
- Project README: [github.com/HikaruEgashira/pi-prompt-enhancer/blob/656f4874b6917a2160a04c527ab5345f67a42b42/README.md](https://github.com/HikaruEgashira/pi-prompt-enhancer/blob/656f4874b6917a2160a04c527ab5345f67a42b42/README.md)

## Limits and data handling

README and prompt rubrics are in Japanese. Draft prompt text is sent to TypeSafe's API as you evaluate it and incurs provider charges; avoid typing secrets into prompts. Not run on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 656f4874b691](https://github.com/HikaruEgashira/pi-prompt-enhancer/tree/656f4874b6917a2160a04c527ab5345f67a42b42). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
