# Goal prompt checklist

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Small local web page that checks a Claude goal prompt against a seven-part checklist, using TypeSafe Jev to judge each part.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sfrieson/rogoff-prompt) |
| Maintainer | [sfrieson](https://github.com/sfrieson). Independently curated. |
| Format | Local Node.js server and web page (no LICENSE file) |
| Requirements | Node.js 22.9+ and a TypeSafe API key. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/jev.js`](https://github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/lib/jev.js) at the pinned commit. |

## When to use

- You want quick feedback on whether a goal prompt for Claude covers goal, context and success criteria.
- You want a minimal example of Jev judging a checklist.

## How it works

The page sends your prompt to a local server, which asks TypeSafe Jev about each of the seven checklist parts (`lib/jev.js` posts to `https://api.typesafe.ai/v1/systemone`) and shows which parts are covered. Integration evidence: [`lib/jev.js`](https://github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/lib/jev.js).

## Get started

```sh
cp .env.example .env
npm start   # open http://localhost:4817
```

Your prompt is sent to TypeSafe. Not run on the review host.

## Examples and demos

- Jev client: [github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/lib/jev.js](https://github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/lib/jev.js)
- Checklist: [github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/lib/checklist.js](https://github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/lib/checklist.js)
- Project README: [github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/README.md](https://github.com/sfrieson/rogoff-prompt/blob/ddf2c868e3f7e51973060569d15465e907d0c19e/README.md)

## Limits and data handling

No LICENSE file, so reuse terms are unverified. The checklist is an interpretation of a third-party video and the project is not affiliated with its author. A sibling project, sfrieson/prompt-coach, covers similar ground.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit ddf2c868e3f7](https://github.com/sfrieson/rogoff-prompt/tree/ddf2c868e3f7e51973060569d15465e907d0c19e). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
