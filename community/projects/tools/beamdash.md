# beamdash

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Web-based inspector for Erlang and Elixir nodes in which optional Jev analysis suggests the next investigation for a selected process.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dskliarov/beamdash) |
| Maintainer | [dskliarov](https://github.com/dskliarov). Independently curated. |
| Format | Elixir and Phoenix web app |
| Requirements | Elixir 1.15+; Erlang/OTP 25+; optional TypeSafe API key in TYPESAFE_API_KEY. |
| License | [GPL-3.0](https://github.com/dskliarov/beamdash/blob/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [lib/beamdash/jev.ex](https://github.com/dskliarov/beamdash/blob/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c/lib/beamdash/jev.ex) at the pinned commit. |

## When to use

- You inspect running Erlang or Elixir processes for memory or message backlogs.
- You want an optional recommendation based on aggregated diagnostic metrics.

## How it works

beamdash calculates derived measurements for a selected process, such as queue growth, memory change and garbage-collection activity. When the user clicks Analyze, Jev (pinned to jev-1.13.0 by default) chooses a next investigation from a fixed set, such as message backlog, heap growth or garbage collection. If the top two options are close, both are shown. The result is a suggestion and changes nothing on the node. Integration evidence: [lib/beamdash/jev.ex](https://github.com/dskliarov/beamdash/blob/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c/lib/beamdash/jev.ex) at the pinned commit.

## Get started

```sh
git clone https://github.com/dskliarov/beamdash.git
cd beamdash
make run
```

Open <http://localhost:4000> and connect to a node. To enable Jev, set TYPESAFE_API_KEY in the environment before starting beamdash, select a process and click Analyze. Clicking Analyze sends metrics to TypeSafe and may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/dskliarov/beamdash/blob/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c/README.md)
- docs/usage.md: [docs/usage.md](https://github.com/dskliarov/beamdash/blob/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c/docs/usage.md)
- docs/demo.exs: [docs/demo.exs](https://github.com/dskliarov/beamdash/blob/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c/docs/demo.exs)
- Jev integration: [lib/beamdash/jev.ex](https://github.com/dskliarov/beamdash/blob/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c/lib/beamdash/jev.ex)

## Limits and data handling

beamdash also contains a built-in local model, and can use self-hosted Kev. According to the README, requests contain derived metrics and never names, process IDs, modules, stacks, messages or state. Analysis requires enough collected history.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 405dd3e6ad7f](https://github.com/dskliarov/beamdash/tree/405dd3e6ad7ff788d4dd6d2602ee8c6ceb18972c). Inspected the upstream README, LICENSE (GPL-3.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
