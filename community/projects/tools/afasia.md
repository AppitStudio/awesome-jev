# afasIA

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Browser speech-transcription demo for Spanish and English that spots words that do not fit and asks TypeSafe Jev to choose a likely intended word or leave the word unchanged.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/adriaansaeez/afasia) |
| Maintainer | [adriaansaeez](https://github.com/adriaansaeez). Independently curated. |
| Format | Local web app (Node.js server plus browser UI; MIT) |
| Requirements | Node.js 22 or later and a TypeSafe API key; downloads a Spanish speech model (134 MB) on first use. |
| License | [MIT](https://github.com/adriaansaeez/afasia/blob/4d762ef3998e87c26100e82eb0f0e201af26dcd8/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/decidir.js`](https://github.com/adriaansaeez/afasia/blob/4d762ef3998e87c26100e82eb0f0e201af26dcd8/server/decidir.js) at the pinned commit. |

## When to use

- You want a demo of speech transcription with Jev-based word correction for aphasia-like word substitutions.
- You want transcription to stay local while only doubtful sentences go to a decision model.

## How it works

Speech is transcribed in the browser. Candidate replacements are generated for words that do not fit, then Jev chooses among the candidates or decides to keep the word; at 80% confidence or more the word is replaced, otherwise options are suggested. The original word stays visible. Integration evidence: [`server/decidir.js`](https://github.com/adriaansaeez/afasia/blob/4d762ef3998e87c26100e82eb0f0e201af26dcd8/server/decidir.js).

## Get started

```sh
git clone https://github.com/adriaansaeez/afasia.git
cd afasia
npm install
cp .env.example .env   # add your TypeSafe key
npm run preparar
npm start              # http://localhost:8787
```

Live decisions send the doubtful sentence and the previous one to TypeSafe and may incur charges. Not run on the review host.

## Examples and demos

- Jev decision step: [github.com/adriaansaeez/afasia/blob/4d762ef3998e87c26100e82eb0f0e201af26dcd8/server/decidir.js](https://github.com/adriaansaeez/afasia/blob/4d762ef3998e87c26100e82eb0f0e201af26dcd8/server/decidir.js)
- Project README: [github.com/adriaansaeez/afasia/blob/4d762ef3998e87c26100e82eb0f0e201af26dcd8/README.md](https://github.com/adriaansaeez/afasia/blob/4d762ef3998e87c26100e82eb0f0e201af26dcd8/README.md)

## Limits and data handling

A demo, not a medical product, and not yet tested with voices of people with aphasia. README is in Spanish. Audio stays on the machine; doubtful sentences are sent to TypeSafe through the local server.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit 4d762ef3998e](https://github.com/adriaansaeez/afasia/tree/4d762ef3998e87c26100e82eb0f0e201af26dcd8). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
