# sealab

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Linux lab that runs agents in systemd environments (realms) with chosen services, images and limits; tasks hold no credentials and reach providers, including TypeSafe Jev through sealab-svc-jev, over a unix socket.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/olix0r/sealab) |
| Maintainer | [olix0r](https://github.com/olix0r). Independently curated. |
| Format | Go services and CLI on systemd (Unlicense) |
| Requirements | Linux with systemd; container images for tasks; provider keys kept on the host. |
| License | [Unlicense](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/UNLICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [internal/inference/jev/jev.go](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/internal/inference/jev/jev.go), [docs/reference/inference.md](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/docs/reference/inference.md) at the pinned commit. |

## When to use

- You want agents isolated in containers that never hold provider keys.
- You want a host-side Jev service shared by sandboxed tasks.

## How it works

Each realm exposes services to its tasks through one unix socket. sealab-svc-jev is an inference service that adds the host's key and forwards System One requests to POST /v1/systemone at `https://api.typesafe.ai`, with call limits per service and realm. Integration evidence: [internal/inference/jev/jev.go](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/internal/inference/jev/jev.go), [docs/reference/inference.md](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/docs/reference/inference.md) at the pinned commit.

## Get started

```sh
sealab realm new reef --bind /model/anthropic=/anthropic --image agent --memory 2G --cpus 2
```

See the README and docs/reference/inference.md for the Jev service commands. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/README.md)
- Jev integration: [internal/inference/jev/jev.go](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/internal/inference/jev/jev.go)
- Jev integration: [docs/reference/inference.md](https://github.com/olix0r/sealab/blob/66337db4448bdbbac661364f80104984b46d19b1/docs/reference/inference.md)

## Limits and data handling

Linux/systemd only. Questions sent through the Jev service go to TypeSafe, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 66337db4448b](https://github.com/olix0r/sealab/tree/66337db4448bdbbac661364f80104984b46d19b1). Inspected the upstream README, LICENSE (Unlicense), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
