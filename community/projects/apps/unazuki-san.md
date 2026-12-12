# Nee nee, kiite yo! Unazuki-san by manji6 (LINE-style chat where Jev decides how a listener nods along)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A Japanese joke prototype styled like a LINE chat: you talk to a listener character, Unazuki-san, who only replies with back-channel phrases ("I see", "really?"). Jev decides the kind and strength of the reply, rule checks in code gate the answer, and the reply comes from the character's phrase dictionary. A "How it works" page explains the flow, the gatekeeper rules and the checks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/manji6/unazuki-san) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://unazuki-san.amanohashi.date/) |
| Pricing and access | The hosted prototype loaded without sign-in on 2026-12-12; no pricing is shown. Self-hosting on Cloudflare Workers needs your own TypeSafe key. |
| Jev evidence | [`src/jev.ts`](https://github.com/manji6/unazuki-san/blob/e33edc0fa2bc2a04be00d637e3edcdafdd88c0bb/src/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/manji6/status/2131703886394396778)). |
| Maintainer | [manji6](https://github.com/manji6) ([@manji6](https://x.com/manji6)). Independently curated. |
| Format | TypeScript Cloudflare Worker + static web app |
| Platform and availability | Web (Cloudflare Workers); hosted prototype or self-host. Japanese UI. |
| Jev's role | Answers four typed questions per message (which kind of back-channel reply, whether you have finished talking, whether agreement is needed, and how strong) so the app can pick one listening reply from a fixed phrase list; Jev never writes text. |
| Requirements | Node.js 22.12+ and a TypeSafe API key (as a Worker secret, or `.dev.vars` locally). Without a key the local app always returns a weak nod. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- A light, fast demo of using typed decisions instead of generation for conversational timing and tone.
- Mismatch: anyone who needs actual answers or advice; the character only nods along.

## How it works

`src/jev.ts` posts the recent conversation as `state` with the four questions from `src/questions.ts` to TypeSafe's `/v1/systemone` endpoint (`jev-latest`) with a 10-second timeout; `src/handler.ts` checks the probabilities against the app's rules and picks a phrase that does not repeat the last two. On any Jev failure the app quietly falls back to a weak nod. Integration evidence: [`src/jev.ts`](https://github.com/manji6/unazuki-san/blob/e33edc0fa2bc2a04be00d637e3edcdafdd88c0bb/src/jev.ts).

## Get started

Install, put your TypeSafe key in `.dev.vars`, and run the Worker locally.

```sh
git clone https://github.com/manji6/unazuki-san.git && cd unazuki-san
npm ci
echo 'TYPESAFE_API_KEY=<your-api-key>' > .dev.vars
npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted prototype: [unazuki-san.amanohashi.date/](https://unazuki-san.amanohashi.date/)
- Typed questions: [github.com/manji6/unazuki-san/blob/e33edc0fa2bc2a04be00d637e3edcdafdd88c0bb/src/questions.ts](https://github.com/manji6/unazuki-san/blob/e33edc0fa2bc2a04be00d637e3edcdafdd88c0bb/src/questions.ts)
- Rule checks and fallback: [github.com/manji6/unazuki-san/blob/e33edc0fa2bc2a04be00d637e3edcdafdd88c0bb/src/handler.ts](https://github.com/manji6/unazuki-san/blob/e33edc0fa2bc2a04be00d637e3edcdafdd88c0bb/src/handler.ts)

## Limits and data handling

No licence file on the reviewed commit. Messages you type go to TypeSafe on the hosted demo's key; conversation history stays in browser memory and is cleared on reload, and only the selected character ID is saved. Prototype; replies come from fixed phrase lists.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit e33edc0fa2bc](https://github.com/manji6/unazuki-san/tree/e33edc0fa2bc2a04be00d637e3edcdafdd88c0bb). Inspected the README, the repository root (no licence file) and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
