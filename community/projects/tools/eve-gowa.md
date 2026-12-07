# eve-gowa by Alejandro García Iglesias (an eve agent extension for your own WhatsApp where Jev checks you really asked before each send and scores incoming messages for alerts)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An extension for the eve agent framework that connects an agent to the owner's own WhatsApp through GOWA (go-whatsapp-web-multidevice). The agent can list, find and read chats, transcribe voice notes and send texts in turns the owner started. Before each send, Jev judges from the owner's own words alone whether they actually asked for it. A webhook channel has Jev score each new message from someone else, and important messages or group mentions become alerts delivered on a channel such as Telegram. Jev scoring is capped at 60 messages per sender and 300 in total per hour.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/alejandroiglesias/eve-gowa) |
| Maintainer | [Alejandro García Iglesias](https://github.com/alejandroiglesias). Independently curated. |
| Format | TypeScript eve extension (release tarball) plus a patched GOWA build |
| Requirements | An eve agent, Node.js with pnpm, Go and git to build the patched GOWA v9.11.0, a phone with WhatsApp to link, and a TypeSafe API key. |
| License | [MIT](https://github.com/alejandroiglesias/eve-gowa/blob/17b97daf82652a8e40e36302dfd21f4a67211c4d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`extension/lib/triage.ts`](https://github.com/alejandroiglesias/eve-gowa/blob/17b97daf82652a8e40e36302dfd21f4a67211c4d/extension/lib/triage.ts) at the pinned commit. |

## When to use

- eve users who want their agent to read and reply on their own WhatsApp, with sends gated on what they actually said.
- Mismatch: business messaging at scale; this is for one person's own account.

## How it works

`extension/lib/triage.ts` calls `decide` from `eve/ai` with `typeSafeAi.decisionModel("jev-1.14.0")` from `@ai-sdk/typesafe-ai` and one `important` question per incoming message; `extension/lib/asked.ts` asks Jev whether the owner's recent words request the pending send. A failed score leaves the message unscored rather than hidden. Integration evidence: [`extension/lib/triage.ts`](https://github.com/alejandroiglesias/eve-gowa/blob/17b97daf82652a8e40e36302dfd21f4a67211c4d/extension/lib/triage.ts).

## Get started

Add the release tarball to your eve agent, build the patched GOWA from the repository, link your phone and mount the extension.

```sh
pnpm add https://github.com/alejandroiglesias/eve-gowa/releases/download/v0.1.1/eve-gowa-0.1.1.tgz
git clone https://github.com/alejandroiglesias/eve-gowa && cd eve-gowa
patches/build-gowa.sh   # builds .runtime/bin/gowa (needs Go)
# then mount it in agent/extensions/whatsapp.ts (see README)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Send-check logic: [github.com/alejandroiglesias/eve-gowa/blob/17b97daf82652a8e40e36302dfd21f4a67211c4d/extension/lib/asked.ts](https://github.com/alejandroiglesias/eve-gowa/blob/17b97daf82652a8e40e36302dfd21f4a67211c4d/extension/lib/asked.ts)
- GOWA patches: [github.com/alejandroiglesias/eve-gowa/tree/17b97daf82652a8e40e36302dfd21f4a67211c4d/patches](https://github.com/alejandroiglesias/eve-gowa/tree/17b97daf82652a8e40e36302dfd21f4a67211c4d/patches)

## Limits and data handling

Message text and sender names go to TypeSafe for scoring. GOWA is an unofficial WhatsApp Web client, so use your own account only and check WhatsApp's terms; the maintainer says the same. Jev's judgements are probabilities, not guarantees.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 17b97daf8265](https://github.com/alejandroiglesias/eve-gowa/tree/17b97daf82652a8e40e36302dfd21f4a67211c4d). Inspected the README, LICENSE and `extension/lib/triage.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
