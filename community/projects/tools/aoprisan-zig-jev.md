# zig-jev by aoprisan (Zig 0.16 Jev client with questions as Zig structs; distinct from jakeknowlton's jev.zig)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Unofficial Zig 0.16 client for TypeSafe's System One API, separate from the listed jakeknowlton jev.zig. You declare questions as a Zig struct (`jev.Yes`, `jev.Choice(enum)`, `jev.Score`); the request JSON is built at compile time and the answer is parsed back into the struct, with retries and a typed error set.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aoprisan/zig-jev) |
| Maintainer | [aoprisan](https://github.com/aoprisan). Independently curated. |
| Format | Zig package (`zig fetch`, v0.1.0) |
| Requirements | Zig 0.16. `TYPESAFE_API_KEY` (optional `TYPESAFE_BASE_URL`, `TYPESAFE_DEFAULT_MODEL`) for live calls. |
| License | [MIT](https://github.com/aoprisan/zig-jev/blob/51390a9751fab2e722fa2f379c2b3b2fd906f3bb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/Client.zig`](https://github.com/aoprisan/zig-jev/blob/51390a9751fab2e722fa2f379c2b3b2fd906f3bb/src/Client.zig) at the pinned commit. |

## When to use

- You write Zig 0.16 and want compile-time-checked Jev questions.
- Mismatch: if you already use the listed jev.zig by jakeknowlton, both cover the same ground; pick by API style.

## How it works

`jev.Client` turns a question struct into a System One request at compile time, posts it to `api.typesafe.ai`, and fills the struct from the response; `askRaw` exposes images and `box` questions as JSON values. Retries with backoff honour `Retry-After`, within a 30 s budget per call. Integration evidence: [`src/Client.zig`](https://github.com/aoprisan/zig-jev/blob/51390a9751fab2e722fa2f379c2b3b2fd906f3bb/src/Client.zig).

## Get started

Fetch the tagged release, add the module in `build.zig`, then run one of the examples with `just`.

```sh
zig fetch --save git+https://github.com/aoprisan/zig-jev#v0.1.0
# or from a clone:
git clone https://github.com/aoprisan/zig-jev && cd zig-jev
just example gate
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Examples (triage, gate, battery): [github.com/aoprisan/zig-jev/tree/51390a9751fab2e722fa2f379c2b3b2fd906f3bb/examples](https://github.com/aoprisan/zig-jev/tree/51390a9751fab2e722fa2f379c2b3b2fd906f3bb/examples)
- Design notes: [github.com/aoprisan/zig-jev/blob/51390a9751fab2e722fa2f379c2b3b2fd906f3bb/docs/DESIGN.md](https://github.com/aoprisan/zig-jev/blob/51390a9751fab2e722fa2f379c2b3b2fd906f3bb/docs/DESIGN.md)
- Related listing: [jev.zig by jakeknowlton](jakeknowlton-jev-zig.md)

## Limits and data handling

Unofficial community client created 2026-12-15 (v0.1.0). The changelog says proxy environment variables are ignored, images and `box` questions are only reachable through `askRaw` and have not been run against the API, and it is tested on Linux only.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 51390a9751fa](https://github.com/aoprisan/zig-jev/tree/51390a9751fab2e722fa2f379c2b3b2fd906f3bb). Inspected the README, LICENSE, CHANGELOG and `src/` at the pinned commit and compared it with the listed jakeknowlton/jev.zig (separate code base, not a fork); nothing was compiled or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
