# terminator-odds by ba703863 (CLI, MCP server and Claude Code skill that returns calibrated yes/no, choice and score answers from Jev in a red cyborg HUD)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Give it a question and some context and a decision model on OpenRouter (default Jev 1.14, which also reads PNG and JPEG) returns a calibrated probability, a choice or a score, shown in a Terminator-style HUD and read aloud. Pipe in a diff, a log or an email; batch several questions from JSON; or ask OpenAI's GPT decisions for a second opinion and get a CONFLICT flag when they disagree. Agents and scripts get the same answer as plain JSON with effects off, and an MCP server exposes `odds`, `choose`, `score` and `decide`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ba703863/terminator-odds) |
| Maintainer | [ba703863](https://github.com/ba703863). Independently curated. |
| Format | Node.js CLI + MCP server + Claude Code plugin (no dependencies) |
| Requirements | Node.js 20+; an OpenRouter API key; optional ElevenLabs key for the voice. |
| License | [MIT](https://github.com/ba703863/terminator-odds/blob/b296dfa25f8f7f81978daa4b5390a591406a8582/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/openrouter.js`](https://github.com/ba703863/terminator-odds/blob/b296dfa25f8f7f81978daa4b5390a591406a8582/src/openrouter.js) at the pinned commit. |

## When to use

- Developers who want quick calibrated yes/no answers in the terminal or from an agent.
- Mismatch: a serious review tool; the HUD and movie clips are the point.

## How it works

`src/openrouter.js` builds the decisions body and posts it to OpenRouter's `/api/alpha/decisions` with `typesafe/jev-1.14` by default (`-m` picks another decisions model). Integration evidence: [`src/openrouter.js`](https://github.com/ba703863/terminator-odds/blob/b296dfa25f8f7f81978daa4b5390a591406a8582/src/openrouter.js).

## Get started

Run it straight from GitHub with npx.

```sh
export OPENROUTER_API_KEY=...
npx -y github:ba703863/terminator-odds "Will it rain on my parade?" -c "Forecast: 80% showers"
git diff | npx -y github:ba703863/terminator-odds "Does this diff introduce a SQL injection?"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Usage (README): [github.com/ba703863/terminator-odds#usage](https://github.com/ba703863/terminator-odds#usage)

## Limits and data handling

Context, piped input and images go to OpenRouter and the chosen model. Not published to npm (runs from GitHub).

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit b296dfa25f8f](https://github.com/ba703863/terminator-odds/tree/b296dfa25f8f7f81978daa4b5390a591406a8582). Inspected the README, LICENSE and `src/openrouter.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
