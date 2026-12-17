# quiz-jev by gacktomo (Japanese buzzer-quiz CLI where Jev decides when to buzz and picks the answer)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A CLI that streams Japanese quiz questions one character at a time, minhaya style, and lets Jev decide when to buzz and then choose the answer's reading one character at a time from four options. You can play yourself, change the reading speed, or swap how the answer is produced after the buzz (Jev alone, Wikipedia vector search with Jev choosing, or Claude Haiku). README in Japanese.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gacktomo/quiz-jev) |
| Maintainer | [gacktomo](https://github.com/gacktomo). Independently curated. |
| Format | CLI (TypeScript on Node.js 23.6+, no dependencies) |
| Requirements | Node.js 23.6+ and a TypeSafe key; the optional `vec` mode needs Python and a 3.5 GB Wikipedia index, and `haiku` mode needs a signed-in `claude` CLI. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.ts`](https://github.com/gacktomo/quiz-jev/blob/3827fcf9bc5c0793e12ffc03d79b0c5a72e03e10/jev.ts) at the pinned commit. |

## When to use

- You want a playful, character-by-character test of when Jev feels confident enough to answer.
- Mismatch: if you need English questions or a polished game.

## How it works

`jev.ts` asks Jev at each character whether to buzz and, after buzzing, which of four characters comes next; `typesafe.ts` calls the TypeSafe API (`jev-latest` by default). Buzz decisions are always Jev's. `--model` can also point at Gemini Decision with a separate key. Integration evidence: [`jev.ts`](https://github.com/gacktomo/quiz-jev/blob/3827fcf9bc5c0793e12ffc03d79b0c5a72e03e10/jev.ts).

## Get started

Copy the example vars file, add your key and start the bot.

```sh
git clone https://github.com/gacktomo/quiz-jev
cd quiz-jev
cp .dev.vars.example .dev.vars   # add your API key
npm start                        # Jev plays
npm start -- --human             # you play
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Answer modes: [github.com/gacktomo/quiz-jev/blob/3827fcf9bc5c0793e12ffc03d79b0c5a72e03e10/README.md](https://github.com/gacktomo/quiz-jev/blob/3827fcf9bc5c0793e12ffc03d79b0c5a72e03e10/README.md)

## Limits and data handling

Question text goes to TypeSafe (or to Claude in `haiku` mode). No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit 3827fcf9bc5c](https://github.com/gacktomo/quiz-jev/tree/3827fcf9bc5c0793e12ffc03d79b0c5a72e03e10). Inspected the README, repository root (no LICENSE file), `jev.ts` and `typesafe.ts` at the pinned commit; not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
