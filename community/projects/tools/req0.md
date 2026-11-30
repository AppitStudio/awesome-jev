# Req0 by Richard Lovell (requirement packs in your repo with a local cockpit; Jev judges when a spec is Ready before a coding agent implements it)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

CLI plus a local HTML cockpit that keeps structured requirement packs in the product repo. A coding agent (Cursor, Copilot, Claude or Codex) interviews you and drafts a frozen-grammar `requirement.md`, a compiler checks the grammar, and Jev judges whether the spec is Ready; only then can the agent implement, and the browser proves the app against the spec, with failures sent back to the agent. Without a TypeSafe key, Check fails closed and Ready stays Not yet. Implementing is optional.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/richjava/req0) |
| Maintainer | [Richard Lovell](https://github.com/richjava). Independently curated. |
| Format | Node.js CLI and local web cockpit (npm `@richjava/req0`) |
| Requirements | Node.js 22.15+; a TypeSafe API key for Check, Implement and Prove; a supported coding agent to draft or implement. |
| License | [MIT](https://github.com/richjava/req0/blob/be05bdbdad7443f75e8f7387fee303de30bbab0a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/richjava/req0/blob/be05bdbdad7443f75e8f7387fee303de30bbab0a/src/jev.ts) at the pinned commit. |

## When to use

- Teams using coding agents who want written, checked requirements and proof before code lands.
- Mismatch: ticket tracking or a hosted product; it is a local CLI.

## How it works

`src/jev.ts` builds the TypeSafe Jev client (needs `TYPESAFE_API_KEY`) that judges the compiled spec; `src/gates.ts` and `src/ready.ts` turn the answers into the Ready gate. Integration evidence: [`src/jev.ts`](https://github.com/richjava/req0/blob/be05bdbdad7443f75e8f7387fee303de30bbab0a/src/jev.ts).

## Get started

Run it from the product repo you are specifying; the cockpit opens on localhost.

```sh
cd /path/to/your-product
echo "TYPESAFE_API_KEY=..." >> .env
npx @richjava/req0 start   # http://127.0.0.1:4370
npx @richjava/req0 check
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Grammar: [github.com/richjava/req0/blob/main/docs/grammar.md](https://github.com/richjava/req0/blob/main/docs/grammar.md)

## Limits and data handling

Spec text and context images are sent to TypeSafe and to the coding agent you choose.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit be05bdbdad74](https://github.com/richjava/req0/tree/be05bdbdad7443f75e8f7387fee303de30bbab0a). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
