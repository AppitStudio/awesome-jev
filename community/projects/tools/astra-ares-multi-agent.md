# Astra-Ares Multi-Agent by Jixiang Chen (patched Codex where Jev picks reasoning effort and, optionally, routes child agents)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An independent project derived from the listed Astra-Ares: a pinned, patched Codex 0.177.3 in which Jev chooses the root agent's reasoning effort (low/medium/high) per turn, and an optional multi-agent mode routes each child task to a model and effort before it starts, with bounded handling when a decision fails.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent) |
| Maintainer | [Jixiang Chen (JixiangChen-Jimmy)](https://github.com/JixiangChen-Jimmy). Independently curated. |
| Format | Node.js CLI wrapper + patched native Codex build |
| Requirements | Node.js 22+, npm, your own Codex login or API access, and a Jev provider key (TypeSafe direct, OpenRouter or Vercel AI Gateway). The prebuilt v0.8.0 bundle targets Linux x86_64 (glibc 2.39+); source builds need Rust. |
| License | [MIT](https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/blob/7a9bd701c4bf447d76e1b65425033e592a40b652/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.mjs`](https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/blob/7a9bd701c4bf447d76e1b65425033e592a40b652/src/jev.mjs) at the pinned commit. |

## When to use

- Codex users who want Jev to scale reasoning effort per turn, or to route child agents by task type, without changing their ordinary `codex` command.
- Mismatch: stock Codex binaries (it needs the pinned patch) or platforms other than the documented Linux bundle without a source build.

## How it works

`src/jev.mjs` builds bounded decision requests and sends them to TypeSafe (`/v1/systemone`, `jev-latest`), OpenRouter Decisions (`typesafe/jev-1.13`) or Vercel AI Gateway, depending on the configured provider; the patched Codex applies the chosen effort or child-agent settings and waits for acknowledgement before the first task input. Integration evidence: [`src/jev.mjs`](https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/blob/7a9bd701c4bf447d76e1b65425033e592a40b652/src/jev.mjs).

## Get started

Install the v0.8.0 bundle (or build from source), configure the Jev provider, then launch with `astra-ares`.

```sh
git clone https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent.git && cd Astra-Ares-Multi-Agent
npm ci
npm run setup -- --provider typesafe --mode adaptive
npm link && ares configure --provider typesafe
astra-ares -C /path/to/project
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Validation and limits: [github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/blob/7a9bd701c4bf447d76e1b65425033e592a40b652/docs/validation.md](https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/blob/7a9bd701c4bf447d76e1b65425033e592a40b652/docs/validation.md)
- Configuration: [github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/blob/7a9bd701c4bf447d76e1b65425033e592a40b652/docs/configuration.md](https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/blob/7a9bd701c4bf447d76e1b65425033e592a40b652/docs/configuration.md)
- Original project: [github.com/miuuyy/Astra-Ares](https://github.com/miuuyy/Astra-Ares)

## Limits and data handling

Turn context (bounded summaries) goes to the configured Jev provider on every routing decision, on your key; model inference uses your separate Codex access. It replaces nothing in your normal Codex install but depends on a pinned Codex version. See the upstream validation and limits page.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 7a9bd701c4bf](https://github.com/JixiangChen-Jimmy/Astra-Ares-Multi-Agent/tree/7a9bd701c4bf447d76e1b65425033e592a40b652). Inspected the README, LICENSE and `src/jev.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
