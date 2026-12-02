# ask-kit-cite by temet-ai (citation check for notes: Jev judges whether each cited passage backs the sentence)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Kit for temet-ai's ask-kit MCP server that checks whether a cited source says what a sentence says. Give it a sentence and its source, or a whole markdown note, and it answers supported, not supported or unsure for each cited sentence, with the passage it checked and Jev's confidence. Code fetches the source (web pages, repository files at a commit, PDFs), picks the passages most likely to hold the fact, and asks Jev one narrow question per passage; code then turns the probabilities into a verdict. A `gate` command runs before a push or merge: it fails unsupported citations and repository links that point at a branch instead of a commit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/temet-ai/ask-kit-cite) |
| Maintainer | [temet-ai](https://github.com/temet-ai) (Dawid du Toit). Independently curated. |
| Format | ask-kit kit (Node.js; `ask-kit kit install temet-ai/ask-kit-cite`) |
| Requirements | ask-kit, Node.js, git and an OpenRouter key; optional `gh` (signed in) and `pdftotext`. |
| License | [MIT](https://github.com/temet-ai/ask-kit-cite/blob/d02113f81e4767685da1278f1a226faa757a7dcb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/jev.mjs`](https://github.com/temet-ai/ask-kit-cite/blob/d02113f81e4767685da1278f1a226faa757a7dcb/lib/jev.mjs) at the pinned commit. |

## When to use

- Writers of design notes and docs who want citations checked before they are pushed.
- Mismatch: general fact-checking without a cited source; it only checks what the sentence cites.

## How it works

`lib/jev.mjs` posts each passage-and-sentence question to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with `typesafe/jev-1.14-20261014` by default, up to six at a time. Integration evidence: [`lib/jev.mjs`](https://github.com/temet-ai/ask-kit-cite/blob/d02113f81e4767685da1278f1a226faa757a7dcb/lib/jev.mjs).

## Get started

Install the kit into ask-kit, then check a sentence or gate a note.

```sh
ask-kit kit install temet-ai/ask-kit-cite
ask-kit run cite check sentence='round() rounds halfway values to the even one.' source='https://docs.python.org/3/library/functions.html#round'
ask-kit run cite gate path=docs/design.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- ask-kit: [github.com/temet-ai/ask-kit](https://github.com/temet-ai/ask-kit)

## Limits and data handling

Passages of the cited sources and your sentences go to OpenRouter/TypeSafe. Needs ask-kit; the gate prints unsure sentences rather than failing them.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit d02113f81e47](https://github.com/temet-ai/ask-kit-cite/tree/d02113f81e4767685da1278f1a226faa757a7dcb). Inspected the README, LICENSE and `lib/jev.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
