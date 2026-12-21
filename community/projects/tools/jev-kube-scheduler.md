# Jev Kube Scheduler

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Experimental Kubernetes GPU scheduler built on Volcano that replaces filter/score plugins with one Jev choice per pending Pod, with code-side validation of the chosen node.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/weiDaXinXin/jev-kube-scheduler) |
| Maintainer | [weiDaXinXin](https://github.com/weiDaXinXin). Independently curated. |
| Format | Go project built on Volcano (Apache-2.0) |
| Requirements | Go toolchain; Kubernetes with Volcano for live use; a TypeSafe key for live decisions. |
| License | [Apache-2.0](https://github.com/weiDaXinXin/jev-kube-scheduler/blob/0b90c1fcdb753b1bab78564e802c6c618942e4b2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`pkg/scheduler/actions/allocate/providers.go`](https://github.com/weiDaXinXin/jev-kube-scheduler/blob/0b90c1fcdb753b1bab78564e802c6c618942e4b2/pkg/scheduler/actions/allocate/providers.go) at the pinned commit. |

## When to use

- You want to study model-driven scheduling where the decision model picks a node or declines.
- You want an offline simulator to replay placement choices without a cluster or API credentials.

## How it works

For each pending Pod, the allocate action sends Pod requirements and node resources to a decision provider (the TypeSafe `jev` provider posts to `https://api.typesafe.ai/v1/systemone`), then validates readiness, capacity and selectors before allocation. Volcano keeps resource accounting and binding. Integration evidence: [`pkg/scheduler/actions/allocate/providers.go`](https://github.com/weiDaXinXin/jev-kube-scheduler/blob/0b90c1fcdb753b1bab78564e802c6c618942e4b2/pkg/scheduler/actions/allocate/providers.go).

## Get started

Clone, build with Go, and try the offline simulator first; live decisions need a TypeSafe key.

```sh
git clone https://github.com/weiDaXinXin/jev-kube-scheduler.git
cd jev-kube-scheduler
go build ./...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/weiDaXinXin/jev-kube-scheduler/blob/0b90c1fcdb753b1bab78564e802c6c618942e4b2/pkg/scheduler/actions/allocate/providers.go](https://github.com/weiDaXinXin/jev-kube-scheduler/blob/0b90c1fcdb753b1bab78564e802c6c618942e4b2/pkg/scheduler/actions/allocate/providers.go)
- Project README: [github.com/weiDaXinXin/jev-kube-scheduler/blob/0b90c1fcdb753b1bab78564e802c6c618942e4b2/README.md](https://github.com/weiDaXinXin/jev-kube-scheduler/blob/0b90c1fcdb753b1bab78564e802c6c618942e4b2/README.md)

## Limits and data handling

Labelled experimental by the author; not a production scheduler. Live use sends cluster resource snapshots to the provider and is billed by it.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit 0b90c1fcdb75](https://github.com/weiDaXinXin/jev-kube-scheduler/tree/0b90c1fcdb753b1bab78564e802c6c618942e4b2). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
