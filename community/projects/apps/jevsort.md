# jevsort

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

macOS command-line tool that uses Jev to organize Google Photos into albums and propose duplicate or unwanted photos for review.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Oyang278/jevathon) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/Oyang278/jevathon](https://github.com/Oyang278/jevathon) — source repository; run from source. |
| Pricing and access | [Source repository](https://github.com/Oyang278/jevathon); requires a Google account and a TypeSafe API key, with inference charges separate. Checked 2027-01-02. |
| Jev evidence | [src/jevsort/jev.py](https://github.com/Oyang278/jevathon/blob/0578ba3a5cc9fc05c64523f6cd9ef0ef6e0f7ef3/src/jevsort/jev.py), [src/jevsort/processor.py](https://github.com/Oyang278/jevathon/blob/0578ba3a5cc9fc05c64523f6cd9ef0ef6e0f7ef3/src/jevsort/processor.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [Oyang278](https://github.com/Oyang278). Independently curated. |
| Format | CLI application |
| Platform and availability | macOS with Google Chrome; hackathon prototype installed from source. |
| Jev's role | Jev chooses an album and estimates whether each photo should be proposed for deletion, based on text descriptions produced locally. |
| Requirements | macOS, Google Chrome, uv, Python 3.12 and TYPESAFE_API_KEY; Google Photos must be in English. |
| License | [MIT](https://github.com/Oyang278/jevathon/blob/0578ba3a5cc9fc05c64523f6cd9ef0ef6e0f7ef3/LICENSE) |

## When to use

- You want to organize your own Google Photos library into albums.
- You want to find likely duplicate or poor-quality photos without automatically deleting them.

## How it works

The tool controls a separate logged-in Chrome profile and analyzes thumbnails locally with CLIP and image statistics. Jev receives only textual descriptions and returns an album choice and a deletion probability. Low-confidence photos go to a review album. No photo is deleted, and album changes can be undone.

## Get started

From a checkout, install dependencies and add TYPESAFE_API_KEY to .env:

```sh
uv sync
open -na "Google Chrome" --args --remote-debugging-port=9222 --user-data-dir="$HOME/.jevathon-chrome"
```

Log in to Google Photos in that Chrome window. The first scan downloads approximately 600 MB of CLIP weights. Scanning sends photo descriptions to the model provider and may incur charges.

```sh
uv run jevsort scan --limit 50
uv run jevsort apply
uv run jevsort apply --yes
```

The first apply command is a dry run; only the command with --yes changes albums.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Oyang278/jevathon/blob/0578ba3a5cc9fc05c64523f6cd9ef0ef6e0f7ef3/README.md)
- Jev integration: [src/jevsort/jev.py](https://github.com/Oyang278/jevathon/blob/0578ba3a5cc9fc05c64523f6cd9ef0ef6e0f7ef3/src/jevsort/jev.py)
- Jev integration: [src/jevsort/processor.py](https://github.com/Oyang278/jevathon/blob/0578ba3a5cc9fc05c64523f6cd9ef0ef6e0f7ef3/src/jevsort/processor.py)

## Limits and data handling

Uses unofficial browser automation that may break when Google Photos changes. Results are saved locally in results.jsonl. Keys beginning with jv_live_ are sent to the third-party service jevtypesafeai.com rather than TypeSafe; JEV_URL can explicitly select an endpoint. Failed Jev calls are retried on a later scan.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit 0578ba3a5cc9](https://github.com/Oyang278/jevathon/tree/0578ba3a5cc9fc05c64523f6cd9ef0ef6e0f7ef3). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
