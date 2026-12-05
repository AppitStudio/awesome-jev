# Jev Casebook by Matin Shahin (eight business decision modules on Jev that automate confident calls and send uncertain ones to a person)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A browser app with eight business decision modules built on Jev: support triage, chatbot answer checks, review moderation, lead qualification, invoice fraud checks, insurance claim triage, refund approval for an AI agent, and coding-agent command approval. Each module asks Jev several independent yes/no or choice questions, shows the probability behind every answer, and lets you tune the thresholds that separate automate, refuse and ask a person, with an estimate of the value per month. It ships 45 example cases and a headless runner.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/MatinShahin/jev-casebook) |
| Maintainer | [Matin Shahin](https://github.com/MatinShahin). Independently curated. |
| Format | Static web app (no dependencies) + optional Node relay server and CLI runner |
| Requirements | A modern browser and your own OpenRouter API key; Node.js 18+ only for the local server, CLI and tests. |
| License | [MIT](https://github.com/MatinShahin/jev-casebook/blob/7e06d1fd8b523babb1d99651a2b008cc77357027/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/app.js`](https://github.com/MatinShahin/jev-casebook/blob/7e06d1fd8b523babb1d99651a2b008cc77357027/src/app.js) at the pinned commit. |

## When to use

- Teams evaluating where Jev could take over routine business decisions, and where a person should stay in the loop.
- Mismatch: a production integration; the modules are worked examples with example inputs.

## How it works

`src/app.js` sends each module's state and typed questions to OpenRouter's Decisions endpoint with model `typesafe/jev-1.13` (or `~typesafe/jev-latest`), then applies the module's thresholds to Jev's probabilities; `server.js` can relay the same call when a browser can't reach OpenRouter directly. Integration evidence: [`src/app.js`](https://github.com/MatinShahin/jev-casebook/blob/7e06d1fd8b523babb1d99651a2b008cc77357027/src/app.js).

## Get started

Use the hosted demo with your own key, or run it locally.

```sh
git clone https://github.com/MatinShahin/jev-casebook.git
cd jev-casebook
npm start                 # http://localhost:4317
# headless: OPENROUTER_API_KEY=... npm run cases
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo (bring your own key): [matinshahin.github.io/jev-casebook/](https://matinshahin.github.io/jev-casebook/)
- Module reference: [github.com/MatinShahin/jev-casebook/blob/7e06d1fd8b523babb1d99651a2b008cc77357027/docs/MODULES.md](https://github.com/MatinShahin/jev-casebook/blob/7e06d1fd8b523babb1d99651a2b008cc77357027/docs/MODULES.md)
- Add a module: [github.com/MatinShahin/jev-casebook/blob/7e06d1fd8b523babb1d99651a2b008cc77357027/docs/ADDING_A_MODULE.md](https://github.com/MatinShahin/jev-casebook/blob/7e06d1fd8b523babb1d99651a2b008cc77357027/docs/ADDING_A_MODULE.md)

## Limits and data handling

Module inputs (tickets, invoices, claims, commands) go to OpenRouter and TypeSafe with your key; the key stays in your browser or goes through your own local relay. Value-per-month figures are the app's own estimates from settings you enter.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 7e06d1fd8b52](https://github.com/MatinShahin/jev-casebook/tree/7e06d1fd8b523babb1d99651a2b008cc77357027). Inspected the README, LICENSE and `src/app.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
