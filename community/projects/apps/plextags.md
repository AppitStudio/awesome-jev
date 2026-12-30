# PlexTags

[All projects](../README.md) · [Web apps](README.md#web-apps)

Local web app for editing genres and collections in a Plex library, with optional Jev classification that proposes genres for review.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jaimerodas/plextags) |
| Tags | `Open source` · `Free source build` |
| Product homepage | [github.com/jaimerodas/plextags](https://github.com/jaimerodas/plextags) — source repository; run from source. |
| Pricing and access | Free to build from source. Manual editing needs no AI key. Optional classification uses your own TypeSafe key, and Jev is a paid classifier; see [TypeSafe](https://typesafe.ai/pricing). Checked 2026-12-30. |
| Jev evidence | [server/classify.py](https://github.com/jaimerodas/plextags/blob/c4bd9d05e2e9ebb6268202cd6c6610a8f4fe6df9/server/classify.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [jaimerodas](https://github.com/jaimerodas). Independently curated. |
| Format | Web app (Python, FastAPI, React) |
| Platform and availability | Web browser on macOS or Linux, run from source alongside a Plex Media Server. |
| Jev's role | Optional. Classify genres asks jev-latest one yes/no question per genre for each title; code keeps up to three genres and queues them for review. |
| Requirements | uv; a Plex account and Plex Media Server; optional TypeSafe API key. |
| License | [MIT](https://github.com/jaimerodas/plextags/blob/c4bd9d05e2e9ebb6268202cd6c6610a8f4fe6df9/LICENSE) |

## When to use

- You want to clean up inconsistent genres across a large Plex library.
- You want automatically suggested metadata changes that remain reviewable before being written.

## How it works

The app shows each genre or collection as a channel and stages every edit in a pending list. Automatic classification sends the title, year, type, synopsis and Wikipedia genre data to TypeSafe, excluding current genres. Failed titles are reported separately. Nothing is written to Plex until the user saves, and saving locks the changed field in Plex.

## Get started

```sh
git clone https://github.com/jaimerodas/plextags.git
cd plextags
bin/dev
```

Open `http://localhost:5173`, sign in with Plex, choose a server and download the library. For automatic genres, put TYPESAFE_API_KEY in data/keys.env, choose Classify genres, review the proposed changes and click Save to Plex.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/jaimerodas/plextags/blob/c4bd9d05e2e9ebb6268202cd6c6610a8f4fe6df9/README.md)
- Jev integration: [server/classify.py](https://github.com/jaimerodas/plextags/blob/c4bd9d05e2e9ebb6268202cd6c6610a8f4fe6df9/server/classify.py)

## Limits and data handling

Automatic classification proposes replacing all genres, including manual corrections, with genres from a fixed list of 16, so review changes before saving. Classification also queries Wikidata and Wikipedia and sends title metadata to TypeSafe; the README says Plex tokens and account data are not sent. TLS verification is disabled for the local Plex connection, and the app is intended for a LAN.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit c4bd9d05e2e9](https://github.com/jaimerodas/plextags/tree/c4bd9d05e2e9ebb6268202cd6c6610a8f4fe6df9). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
