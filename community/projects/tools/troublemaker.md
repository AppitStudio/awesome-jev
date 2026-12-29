# Troublemaker

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Self-hosted bug reporting pipeline for macOS and iOS that uses TypeSafe Jev to file annotated screenshots into the right project of a Gitea tracker.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kdimtriCP/tmapp) |
| Maintainer | [kdimtriCP](https://github.com/kdimtriCP). Independently curated. |
| Format | Self-hosted server and Apple clients (Go, Swift) |
| Requirements | Go 1.27 server and a Gitea repository with existing project labels; macOS 27 and Xcode 27 for the macOS client, or iOS 26 for the embedded module; a TypeSafe API key. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [server/triage.go](https://github.com/kdimtriCP/tmapp/blob/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa/server/triage.go), [server/deploy/tm.service](https://github.com/kdimtriCP/tmapp/blob/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa/server/deploy/tm.service) at the pinned commit. |

## When to use

- You maintain several projects and want bug reports routed automatically.
- You want a small example of confidence-based fallback routing.

## How it works

The server stores each report and asks Jev a choice question using the report text and application metadata, with candidate projects and hints from projects.yaml. If there is no answer, an unknown answer or confidence below a configured threshold, the report goes to a fallback project and the issue records why. A marker in each issue prevents duplicate filing after restarts. Integration evidence: [server/triage.go](https://github.com/kdimtriCP/tmapp/blob/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa/server/triage.go), [server/deploy/tm.service](https://github.com/kdimtriCP/tmapp/blob/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa/server/deploy/tm.service) at the pinned commit.

## Get started

Build and test the server offline:

```sh
cd server
go build -o tm ./cmd/tm
go test ./...
```

To run it, create projects.yaml and set all configuration variables listed upstream, including `TM_JEV_URL=https://api.typesafe.ai/v1/systemone`, TM_JEV_MODEL and TYPESAFEAPIKEY_PASSWORD. Then build the macOS client as described in the README. Live reports send text and metadata to TypeSafe and may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/kdimtriCP/tmapp/blob/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa/README.md)
- Jev integration: [server/triage.go](https://github.com/kdimtriCP/tmapp/blob/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa/server/triage.go)
- Jev integration: [server/deploy/tm.service](https://github.com/kdimtriCP/tmapp/blob/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa/server/deploy/tm.service)

## Limits and data handling

No license file was present at the reviewed commit. The clients' user-facing strings and filed issues are in Russian. The server uses plain HTTP and is meant to run behind TLS on a private network. Screenshots are uploaded to Gitea; failed reports keep their files and are not retried automatically.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit 77c4f69ca51e](https://github.com/kdimtriCP/tmapp/tree/77c4f69ca51e43e5f6798bc80f25ae298ab0f7fa). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
