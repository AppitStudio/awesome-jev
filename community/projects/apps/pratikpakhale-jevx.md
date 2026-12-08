# JevX by Pratik Pakhale (a BYOK Chrome extension that filters your X timeline with plain-English rules judged by Jev)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Chrome extension that cleans up the X timeline: you write rules in plain English ("written mainly to provoke anger", "promotes a memecoin"), each with a threshold and an action, and Jev checks each post before it scrolls into view. Hide rules can label, blur, collapse or remove a post; highlight rules add a gold border or pin it to a floating list. It includes templates (rage bait, engagement bait, AI slop, crypto shilling, self-promotion, deep technical insight), a rule tester, per-post caching so threshold changes don't call Jev again, account lists and auto-mute, correction-based threshold learning, a daily digest and spend controls. It fails open: with no key, a reached cap or an API error, posts stay visible. Not the same project as the separately listed hawkyre jevx.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/pratikpakhale/jevx) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/pratikpakhale/jevx#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. You supply your own TypeSafe API key; usage is billed to your TypeSafe account, with a daily call cap and monthly budget alert in the extension. Checked 2026-12-08. |
| Jev evidence | [`lib/jev/client.ts`](https://github.com/pratikpakhale/jevx/blob/15c9fc77f86fd74be1283a1100cebf23b53ffdb7/lib/jev/client.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Pratik Pakhale](https://github.com/pratikpakhale). Independently curated. |
| Format | Chrome MV3 extension (WXT, TypeScript) |
| Platform and availability | Chrome (Manifest V3), loaded unpacked from a source build; not verified on the Chrome Web Store. |
| Jev's role | Answers each rule's question for each post; the extension applies the threshold and action. |
| Requirements | Chrome, Node 22.12+ and pnpm to build, and a TypeSafe API key. |
| License | [MIT](https://github.com/pratikpakhale/jevx/blob/15c9fc77f86fd74be1283a1100cebf23b53ffdb7/LICENSE) |

## When to use

- X users who want their own plain-English filters for rage bait, slop or promotions, using their own key.
- Mismatch: Firefox or Safari users; it is built for Chrome.

## How it works

`lib/jev/client.ts` calls TypeSafe's `systemOne` with each post's state and the rule questions from `lib/jev/questions.ts`; the model defaults to `jev-latest` in `lib/settings/schema.ts`. The key is sent only to `api.typesafe.ai`. Integration evidence: [`lib/jev/client.ts`](https://github.com/pratikpakhale/jevx/blob/15c9fc77f86fd74be1283a1100cebf23b53ffdb7/lib/jev/client.ts).

## Get started

Build it from source and load the unpacked extension, then paste a TypeSafe key on the settings page.

```sh
git clone https://github.com/pratikpakhale/jevx && cd jevx
pnpm install
pnpm build
# chrome://extensions -> Developer mode -> Load unpacked -> dist/chrome-mv3
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video: [github.com/pratikpakhale/jevx/blob/15c9fc77f86fd74be1283a1100cebf23b53ffdb7/docs/demo.mp4](https://github.com/pratikpakhale/jevx/blob/15c9fc77f86fd74be1283a1100cebf23b53ffdb7/docs/demo.mp4)
- Rule questions: [github.com/pratikpakhale/jevx/blob/15c9fc77f86fd74be1283a1100cebf23b53ffdb7/lib/jev/questions.ts](https://github.com/pratikpakhale/jevx/blob/15c9fc77f86fd74be1283a1100cebf23b53ffdb7/lib/jev/questions.ts)

## Limits and data handling

For each post the extension sends its text to TypeSafe, plus the author's handle and any quoted post unless you turn those off; promoted posts are never sent. Verdicts and stats stay in local IndexedDB. Filtering X's page may conflict with X's terms; check before relying on it.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 15c9fc77f86f](https://github.com/pratikpakhale/jevx/tree/15c9fc77f86fd74be1283a1100cebf23b53ffdb7). Inspected the README, LICENSE and `lib/jev/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
