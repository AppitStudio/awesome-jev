# Steer

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Voice-driven computer-use agent for Linux shown as a small pill near the top of the screen; Jev reads the running transcript, flags requests, and turns speech into typed changes to the task list.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/motionharvest/steer) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/motionharvest/steer](https://github.com/motionharvest/steer) — source repository; run from source. |
| Pricing and access | Free source build (MIT). Needs your own Modulate and TypeSafe keys, plus a Claude plan for the worker. Checked 2026-12-26. |
| Jev evidence | [rust/link.rs](https://github.com/motionharvest/steer/blob/f031c26e62c2178afe8f93531bb17a706b0c965a/rust/link.rs), [rust/intent.rs](https://github.com/motionharvest/steer/blob/f031c26e62c2178afe8f93531bb17a706b0c965a/rust/intent.rs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [motionharvest](https://github.com/motionharvest). Independently curated. |
| Format | Linux desktop app (Rust) with an on-screen pill and panel |
| Platform and availability | Linux desktop; built from source with Rust (cargo). |
| Jev's role | Jev flags stretches of speech that may be requests and judges whether each is a detail about an existing task, new work, a command to Steer, or talk; it also links speech to tasks. A Claude-driven worker carries out the tasks. |
| Requirements | Linux with parecord, Rust toolchain, the claude command signed in, use-linux, and Modulate and TypeSafe API keys. |
| License | [MIT](https://github.com/motionharvest/steer/blob/f031c26e62c2178afe8f93531bb17a706b0c965a/LICENSE) |

## When to use

- You want to drive Linux desktop tasks by voice and keep a visible task list.
- You want an example of Jev turning live speech into typed task-list changes.

## How it works

Speech streams to Modulate. Jev reads the transcript and decides how each stretch relates to the task list; the worker performs tasks on screen, and you can redirect it by speaking.

## Get started

```sh
cargo build --release
./target/release/steer
```

`--rehearse` swaps the worker for a stand-in. Speech text goes to Jev. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/motionharvest/steer/blob/f031c26e62c2178afe8f93531bb17a706b0c965a/README.md)
- Jev integration: [rust/link.rs](https://github.com/motionharvest/steer/blob/f031c26e62c2178afe8f93531bb17a706b0c965a/rust/link.rs)
- Jev integration: [rust/intent.rs](https://github.com/motionharvest/steer/blob/f031c26e62c2178afe8f93531bb17a706b0c965a/rust/intent.rs)

## Limits and data handling

Transcripts are sent to TypeSafe; audio goes to Modulate. Linux only.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit f031c26e62c2](https://github.com/motionharvest/steer/tree/f031c26e62c2178afe8f93531bb17a706b0c965a). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
