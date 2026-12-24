# Preguntas (tool-jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Mac desktop app (Tauri) for writing Jev questions (Noul, Choice, Score), trying them on sample content, and running saved eval cases to see which answers improved or got worse.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/efracodes/tool-jev) |
| Maintainer | [efracodes](https://github.com/efracodes). Independently curated. |
| Format | macOS desktop app (Tauri, TypeScript, SQLite; MIT) |
| Requirements | macOS 14.5 or newer, Node.js 24 and Rust to build from source (no download yet), and a TypeSafe API key for live calls. |
| License | [MIT](https://github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src-tauri/src/main.rs`](https://github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/src-tauri/src/main.rs) at the pinned commit. |

## When to use

- You want to draft and compare Jev question wordings in a desktop UI instead of scripts.
- You want to keep labelled eval cases and track whether question changes improved accuracy.

## How it works

Preguntas stores question groups, eval cases and results in a local SQLite database. The Try view sends all questions in a group to Jev in one call and shows each answer probability; the Evals view runs saved cases in parallel (up to 20 at a time) and compares with the previous run. Questions can be copied as JSON for use in code. Integration evidence: [`src-tauri/src/main.rs`](https://github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/src-tauri/src/main.rs).

## Get started

```sh
git clone https://github.com/efracodes/tool-jev.git
cd tool-jev
npm install
npm run build -- --bundles app
```

The app is written to `src-tauri/target/release/bundle/macos/Preguntas.app`. Add your TypeSafe key under **⋯ → Conexión con Jev**. Live calls send content and questions to TypeSafe and may incur charges. Build not run on the review host.

## Examples and demos

- Design notes: [github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/docs/design.md](https://github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/docs/design.md)
- Jev client: [github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/src/jev.ts](https://github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/src/jev.ts)
- Project README: [github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/README.md](https://github.com/efracodes/tool-jev/blob/36ac3b502e8a212154480131e6fea313bd2e4735/README.md)

## Limits and data handling

README and UI are in Spanish. Box (image) questions are not supported yet, and there is no prebuilt download. Questions, cases and results stay in local SQLite and the key is kept in the system keychain; only the content and questions you send go to TypeSafe.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit 36ac3b502e8a](https://github.com/efracodes/tool-jev/tree/36ac3b502e8a212154480131e6fea313bd2e4735). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
