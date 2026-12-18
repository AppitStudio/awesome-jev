# ReplySieve

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Rust CLI, MCP server, and library that moderates comments into approve, reject, or needs-review using local pre-checks and Jev (`~typesafe/jev-latest` default) on OpenRouter.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zeroonething/replysieve) |
| Maintainer | [zeroonething](https://github.com/zeroonething). Independently curated. |
| Format | CLI, MCP server, and Rust library (Rust, Apache-2.0 OR MIT) |
| Requirements | Rust toolchain (or Docker) and `OPENROUTER_API_KEY` for model verdicts (local pre-checks run offline). |
| License | [Apache-2.0 OR MIT](https://github.com/zeroonething/replysieve/blob/a0b613e519c3fec349b67924dbc42797c6dce3ac/LICENSE-APACHE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/openrouter.rs`](https://github.com/zeroonething/replysieve/blob/a0b613e519c3fec349b67924dbc42797c6dce3ac/src/openrouter.rs) at the pinned commit. |

## When to use

- Moderating blog, forum, or community comments with free deterministic pre-checks followed by a single typed Jev decision.
- Integrating fail-closed comment moderation (`needs_review` on model failure) as a Rust crate, CLI, or MCP server.

## How it works

Free local pre-checks reject obvious spam or stock praise without a network call; remaining comments go through `src/openrouter.rs` to OpenRouter's decisions endpoint. `src/lib.rs` sets `DEFAULT_MODEL = "~typesafe/jev-latest"` as the default model list, with optional fallback ordering across other OpenRouter decision models. If no model answers, ReplySieve returns `needs_review` (`model_unavailable`) rather than approving silently. Integration evidence: [`src/openrouter.rs`](https://github.com/zeroonething/replysieve/blob/a0b613e519c3fec349b67924dbc42797c6dce3ac/src/openrouter.rs).

## Get started

Clone the repository, build with Cargo, and set `OPENROUTER_API_KEY` to evaluate comments.

```sh
git clone https://github.com/zeroonething/replysieve.git
cd replysieve
cargo build --release
export OPENROUTER_API_KEY="your-key"
./target/release/replysieve --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/zeroonething/replysieve/blob/a0b613e519c3fec349b67924dbc42797c6dce3ac/README.md](https://github.com/zeroonething/replysieve/blob/a0b613e519c3fec349b67924dbc42797c6dce3ac/README.md)
- Default model and checker logic: [github.com/zeroonething/replysieve/blob/a0b613e519c3fec349b67924dbc42797c6dce3ac/src/lib.rs](https://github.com/zeroonething/replysieve/blob/a0b613e519c3fec349b67924dbc42797c6dce3ac/src/lib.rs)

## Limits and data handling

Dual-licensed under Apache-2.0 or MIT (see `LICENSE-APACHE` and `LICENSE-MIT`). Comments that pass local pre-checks are sent to OpenRouter. Users may configure alternative OpenRouter decision models in `models`. Not compiled or run live on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit a0b613e519c3](https://github.com/zeroonething/replysieve/tree/a0b613e519c3fec349b67924dbc42797c6dce3ac). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
