# jev-newbie by miles990 (a bilingual beginner's starter kit for Jev with ask, pick and rate commands and a results viewer)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hands-on guide for people new to Jev, in English and Traditional Chinese, that starts from an everyday message: ask whether it needs a reply, sort it into a category and rate how urgent it is. A small Node CLI runs each exercise and builds an HTML report of your past results, and the repo adds curl and JavaScript examples, a tutorial and a showcase.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/miles990/jev-newbie) |
| Maintainer | [miles990](https://github.com/miles990). Independently curated. |
| Format | Node.js CLI + tutorial |
| Requirements | Node.js 20+; a TypeSafe API key. |
| License | [MIT](https://github.com/miles990/jev-newbie/blob/f67861c888d962a6d38f571e72d043fadbbc2c64/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`bin/jev.mjs`](https://github.com/miles990/jev-newbie/blob/f67861c888d962a6d38f571e72d043fadbbc2c64/bin/jev.mjs) at the pinned commit. |

## When to use

- Beginners, including non-programmers, who want to see what Jev returns before building anything.
- Mismatch: experienced developers looking for an SDK.

## How it works

`bin/jev.mjs` sends your text and question to Jev (`https://api.typesafe.ai/v1/systemone`) and prints the probability (`ask`), the chosen category (`pick`) or the score (`rate`); `view` renders saved runs to `runs/report.html`. Integration evidence: [`bin/jev.mjs`](https://github.com/miles990/jev-newbie/blob/f67861c888d962a6d38f571e72d043fadbbc2c64/bin/jev.mjs).

## Get started

Download or clone the project, set your key and run the first exercise.

```sh
git clone https://github.com/miles990/jev-newbie && cd jev-newbie
export TYPESAFE_API_KEY=...
node bin/jev.mjs ask "Does this message need a reply from me?" --text "Want to have dinner on Saturday?"
node bin/jev.mjs view
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- 繁體中文 README: [github.com/miles990/jev-newbie/blob/main/README.zh-TW.md](https://github.com/miles990/jev-newbie/blob/main/README.zh-TW.md)

## Limits and data handling

Each judgment sends the text to TypeSafe and is billed to your key.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit f67861c888d9](https://github.com/miles990/jev-newbie/tree/f67861c888d962a6d38f571e72d043fadbbc2c64). Inspected the README, LICENSE and `bin/jev.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
