# espresso by thesnarkitecht (small Rust terminal agent where an OpenRouter LLM writes the code and Jev makes the calls: context, command safety, done-or-not and clicks)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

One ~7 MB Rust binary for Linux. The "barista" is any OpenRouter LLM that plans, writes code and runs tools; Jev decides around it. One fan-out request picks which memory facts, skills, tools and playbook go into the prompt; every bash command outside a static risk list (sudo, `rm -rf`, force pushes, deploys, secrets) runs only if Jev rates it at least 0.9 reversible and on-task; Jev reads the evidence for each success criterion before it counts as done; in the built-in Chrome driver Jev picks the element to click; and after real work it decides what is worth keeping as a skill or memory.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/thesnarkitecht/espresso) |
| Maintainer | [Ryan (thesnarkitecht)](https://github.com/thesnarkitecht). Independently curated. |
| Format | Rust CLI (Linux) |
| Requirements | Linux; an OpenRouter API key; a TypeSafe API key (or Jev through OpenRouter); Chrome/Chromium for browsing. |
| License | [MIT](https://github.com/thesnarkitecht/espresso/blob/26608be1cf3d4666067314d2046adaeb0907e3fa/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.rs`](https://github.com/thesnarkitecht/espresso/blob/26608be1cf3d4666067314d2046adaeb0907e3fa/src/jev.rs) at the pinned commit. |

## When to use

- Developers who want a light agent CLI with probability-gated command safety.
- Mismatch: macOS or Windows; it targets Linux.

## How it works

`src/jev.rs` builds the pour, command-safety, criteria and learning questions and sends them through `llm::systemone` to TypeSafe's `/v1/systemone` (or OpenRouter's `~typesafe/jev-latest`). Integration evidence: [`src/jev.rs`](https://github.com/thesnarkitecht/espresso/blob/26608be1cf3d4666067314d2046adaeb0907e3fa/src/jev.rs).

## Get started

Install the binary, run setup with your keys, then open the bar.

```sh
curl -fsSL https://raw.githubusercontent.com/thesnarkitecht/espresso/main/install.sh | sh
espresso setup   # OpenRouter + TypeSafe keys
espresso
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README walkthrough: [github.com/thesnarkitecht/espresso#readme](https://github.com/thesnarkitecht/espresso#readme)

## Limits and data handling

Prompts, tool output and command text go to OpenRouter and TypeSafe. Commands Jev approves still run on your machine; the 0.9 gates are the author's defaults.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 26608be1cf3d](https://github.com/thesnarkitecht/espresso/tree/26608be1cf3d4666067314d2046adaeb0907e3fa). Inspected the README, LICENSE and `src/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
