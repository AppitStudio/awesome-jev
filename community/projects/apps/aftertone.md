# Aftertone 余音 by Emanon4 (open-source music discovery site where Jev scores candidate songs to pick the next seven)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Give it one song you like and Aftertone recalls candidates from a 145,000-track Deezer metadata index, pre-ranks 600 of them by metadata links, then has Jev score each one to return two sets of seven songs (one per artist). Feedback steers the next round, favourites stay in the browser, and you can open each pick in Spotify, Apple Music, NetEase and other services. Chinese and English UI; installable as a PWA.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Emanon4/aftertone) |
| Tags | `Open source` · `Free` |
| Product homepage | [Product homepage](https://emanon4.github.io/aftertone/) |
| Pricing and access | The public site is free to use and runs on the maintainer's Jev key with daily round limits; you can paste your own Jev key or an OpenAI-compatible key instead. Self-hosting needs a TypeSafe key and a Cloudflare account. The README notes the Deezer API terms allow non-commercial use only. Checked 2026-12-14. |
| Jev evidence | [`lib/server/recommend.ts`](https://github.com/Emanon4/aftertone/blob/d13c299132bccd338f7d94e06f18fe58ec44a808/lib/server/recommend.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Emanon4](https://github.com/Emanon4). Independently curated. |
| Format | Web app (React + Cloudflare Worker, TypeScript) |
| Platform and availability | Web app (GitHub Pages front end, Cloudflare Worker + D1 + Durable Object back end); PWA. |
| Jev's role | Scorer: Jev (`jev-latest` by default) scores each pre-ranked candidate against the seed song's metadata and your stated preferences. It does not analyse audio. Users can switch to an OpenAI, DeepSeek or Qwen OpenAI-compatible model. |
| Requirements | Just a browser for the public site; self-hosting needs Node 22.13+, Wrangler and `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/Emanon4/aftertone/blob/d13c299132bccd338f7d94e06f18fe58ec44a808/LICENSE) |

## When to use

- Listeners who want a handful of next songs from one seed track, with reasons based on metadata links rather than an opaque feed.
- Mismatch: sound-based recommendations (it never hears the audio) or commercial use, since the Deezer metadata terms are non-commercial.

## How it works

`lib/server/recommend.ts` posts batches of score questions to `https://api.typesafe.ai/v1/systemone` (`jev-latest` unless set) and turns the answers into the final ranking; `lib/server/model-provider.ts` keeps Jev on the fixed official endpoint and gates any OpenAI-compatible alternative to an allowlist. Integration evidence: [`lib/server/recommend.ts`](https://github.com/Emanon4/aftertone/blob/d13c299132bccd338f7d94e06f18fe58ec44a808/lib/server/recommend.ts).

## Get started

Open the public site, or run it locally with your own key.

```sh
npm ci
echo "TYPESAFE_API_KEY=..." > .dev.vars
npx wrangler d1 migrations apply DB --local --config wrangler.api.jsonc
npm run dev:api & npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Public site: [emanon4.github.io/aftertone/](https://emanon4.github.io/aftertone/)
- How recommendations work: [github.com/Emanon4/aftertone/blob/d13c299132bccd338f7d94e06f18fe58ec44a808/docs/how-it-works.md](https://github.com/Emanon4/aftertone/blob/d13c299132bccd338f7d94e06f18fe58ec44a808/docs/how-it-works.md)
- Privacy notes: [github.com/Emanon4/aftertone/blob/d13c299132bccd338f7d94e06f18fe58ec44a808/PRIVACY.md](https://github.com/Emanon4/aftertone/blob/d13c299132bccd338f7d94e06f18fe58ec44a808/PRIVACY.md)

## Limits and data handling

Song metadata, the seed and your free-text preferences go to TypeSafe (or the model you choose); personal keys are held in memory only and D1 stores a SHA-256 fingerprint for quota checks, per PRIVACY.md. Recommendations rest on metadata (related artists, curated groups, era), not audio. Music metadata, covers and previews are outside the MIT licence.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit d13c299132bc](https://github.com/Emanon4/aftertone/tree/d13c299132bccd338f7d94e06f18fe58ec44a808). Inspected the README, LICENSE, PRIVACY.md and `lib/server/recommend.ts` at the pinned commit and checked that the public site returns HTTP 200; nothing was installed and no recommendation round was run. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
