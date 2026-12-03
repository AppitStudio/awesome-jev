# Ripple in awesome-llm-apps (Google Docs extension: change one fact and Jev finds the other sentences that now disagree)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Chrome or Brave extension plus a small local backend from the awesome-llm-apps collection. Enable it on a Google Doc, change a date, plan or requirement, and about two seconds after you stop typing Jev flags the sentences that conflict with the edit, marked with numbered margin notes. Gemini 3.5 Flash-Lite then drafts a fix for each one (replace, remove, keep or ask for missing information); nothing changes until you click.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Shubhamsaboo/awesome-llm-apps) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Shubhamsaboo/awesome-llm-apps#readme) (source-built; no separate product site verified). |
| Pricing and access | Free Apache-2.0 source build; BYOK TypeSafe and Gemini costs. Checked 2026-12-03. |
| Jev evidence | [`advanced_llm_apps/ripple/jev.mjs`](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/b3b6915e897d44f2721144ba325d317938eb8cc0/advanced_llm_apps/ripple/jev.mjs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/GitTrend0x/status/2128482035522064806)). |
| Maintainer | [Shubham Saboo (Shubhamsaboo)](https://github.com/Shubhamsaboo), in the awesome-llm-apps collection. Independently curated. |
| Format | Browser extension + local Node.js backend |
| Platform and availability | Chrome or Brave (load unpacked) with a local Node backend on 127.0.0.1:4212. |
| Jev's role | Finds the sentences that contradict the edited fact; Gemini only drafts the suggested fixes. |
| Requirements | Node.js 22+; TypeSafe and Gemini API keys in the backend's `.env`. |
| License | [Apache-2.0](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/b3b6915e897d44f2721144ba325d317938eb8cc0/LICENSE) |

## When to use

- Writers of specs, plans and policies where one change has to be carried through the whole document.
- Mismatch: formatting-heavy docs, tables or Suggesting mode, which the README says need more validation.

## How it works

`advanced_llm_apps/ripple/jev.mjs` sends the before-and-after wording and the tab's sentences to `jev-latest` through the TypeSafe API; `server.mjs` serves the extension and `suggestions.mjs` calls Gemini for the fixes. Integration evidence: [`advanced_llm_apps/ripple/jev.mjs`](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/b3b6915e897d44f2721144ba325d317938eb8cc0/advanced_llm_apps/ripple/jev.mjs).

## Get started

Clone the collection, add both keys, start the backend and load the extension folder.

```sh
git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git
cd awesome-llm-apps/advanced_llm_apps/ripple
cp .env.example .env   # TYPESAFE_API_KEY, GEMINI_API_KEY
npm start
# chrome://extensions -> Load unpacked -> advanced_llm_apps/ripple/extension/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Ripple README: [github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_llm_apps/ripple](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_llm_apps/ripple)

## Limits and data handling

Checks send the edit and the active tab's sentences (up to 120 sentences / 30,000 characters) to TypeSafe; fixes send flagged sentences and nearby context to Google. Uses extension-facing Google Docs interfaces that Google can change.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit b3b6915e897d](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/b3b6915e897d44f2721144ba325d317938eb8cc0). Inspected the Ripple README, the collection's Apache-2.0 LICENSE, `jev.mjs`, `server.mjs` and the extension sources in a sparse checkout at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
