# notme

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Gmail command-line tool that uses Jev to find mail meant for someone else and archives or labels it, with dry runs and undo.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sjcoder/notme) |
| Maintainer | [sjcoder](https://github.com/sjcoder). Independently curated. |
| Format | Python CLI (Gmail) |
| Requirements | uv; a TypeSafe API key in TYPESAFE_API_KEY; a Google Cloud desktop OAuth client with the Gmail API enabled. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/notme/jev.py](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/src/notme/jev.py), [src/notme/pipeline.py](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/src/notme/pipeline.py) at the pinned commit. |

## When to use

- Your mailbox receives legitimate messages addressed to people with similar names.
- You want to review proposed mail cleanup before applying it.

## How it works

The app first protects known correspondents, starred mail, allowlisted senders and login codes locally. For other messages it sends the owner profile, sender, recipient, subject and the first 1,500 characters, with links removed, to jev-1.16.0. Jev answers user-written yes/no questions. Code compares the probabilities with each rule's thresholds: confident matches are labeled or archived, uncertain ones stay for review. Invalid or partial answers raise an error. Integration evidence: [src/notme/jev.py](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/src/notme/jev.py), [src/notme/pipeline.py](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/src/notme/pipeline.py) at the pinned commit.

## Get started

Install and copy the example configuration:

```sh
uv tool install git+https://github.com/sjcoder/notme
mkdir -p ~/.config/notme
curl -o ~/.config/notme/config.toml https://raw.githubusercontent.com/sjcoder/notme/master/config.example.toml
```

Edit the configuration, export TYPESAFE_API_KEY, then sign in read-only and scan:

```sh
notme login you@gmail.com
notme scan --limit 500
notme report
```

A dry run still sends unprotected mail to TypeSafe and may incur charges. Applying changes requires a separate login with --allow-changes.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/README.md)
- config.example.toml: [config.example.toml](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/config.example.toml)
- docs/design.md: [docs/design.md](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/docs/design.md)
- Jev integration: [src/notme/jev.py](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/src/notme/jev.py)
- Jev integration: [src/notme/pipeline.py](https://github.com/sjcoder/notme/blob/9ce997bf26037e6e79e857eee411e408555f69f7/src/notme/pipeline.py)

## Limits and data handling

Gmail only; no license file, so reuse terms are unverified. Private mail content is sent to TypeSafe. Google expires logins after 7 days while the OAuth app is in Testing status. Separate explicit commands can unsubscribe or move archived mail to Trash.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 9ce997bf2603](https://github.com/sjcoder/notme/tree/9ce997bf26037e6e79e857eee411e408555f69f7). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
