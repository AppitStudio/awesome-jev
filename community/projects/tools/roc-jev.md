# roc-jev by aoprisan (pure Roc package for typed Jev decisions: choice labels as compiler-checked tag unions)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Unofficial Roc package for TypeSafe's System One API. Choice options are Roc tag unions, so the tags you write are the labels sent to Jev and the answer comes back as one of those tags. The package only builds request bodies and parses responses; your app sends the HTTP call, and a mock answers offline.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/aoprisan/roc-jev) |
| Maintainer | [aoprisan](https://github.com/aoprisan). Independently curated. |
| Format | Roc package (release bundle, 0.2.0) |
| Requirements | A Roc compiler (new compiler; examples use basic-cli 0.28.1). `TYPESAFE_API_KEY` for live calls made by your app. |
| License | [MIT](https://github.com/aoprisan/roc-jev/blob/1f8dd27f02fdca4ee0a0deac433c613c2ef82588/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/Request.roc`](https://github.com/aoprisan/roc-jev/blob/1f8dd27f02fdca4ee0a0deac433c613c2ef82588/src/Request.roc) at the pinned commit. |

## When to use

- You write Roc and want Jev choice answers as compiler-checked tag unions.
- Mismatch: mainstream stacks, where the official Python or TypeScript SDKs are simpler; you still have to send the HTTP request yourself.

## How it works

`Request.new` builds the System One request from a model, a state and typed questions (choice, noul, score, box); `Response.from_http` parses the answer back into the same tags, and `Mock.answer_with` returns canned answers for offline runs. The package itself does no networking and never reads the environment. Integration evidence: [`src/Request.roc`](https://github.com/aoprisan/roc-jev/blob/1f8dd27f02fdca4ee0a0deac433c613c2ef82588/src/Request.roc).

## Get started

Add the release bundle to your Roc app header, then run the bundled offline mock example or the basic-cli triage example.

```sh
# in your app header:
# jev: "https://github.com/aoprisan/roc-jev/releases/download/0.2.0/HiD5aXGkVmzfEMZeib4akqh6cwVge7s6jBg74ucM2zxj.tar.zst"
git clone https://github.com/aoprisan/roc-jev && cd roc-jev
roc examples/mock.roc
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Offline mock: [github.com/aoprisan/roc-jev/blob/1f8dd27f02fdca4ee0a0deac433c613c2ef82588/examples/mock.roc](https://github.com/aoprisan/roc-jev/blob/1f8dd27f02fdca4ee0a0deac433c613c2ef82588/examples/mock.roc)
- Live triage on basic-cli: [github.com/aoprisan/roc-jev/blob/1f8dd27f02fdca4ee0a0deac433c613c2ef82588/examples/triage.roc](https://github.com/aoprisan/roc-jev/blob/1f8dd27f02fdca4ee0a0deac433c613c2ef82588/examples/triage.roc)
- API documentation: [aoprisan.github.io/roc-jev/](https://aoprisan.github.io/roc-jev/)

## Limits and data handling

Unofficial community package, created 2026-12-15 with three releases that day; the API surface may still change. Requests you send carry your state (and any attached images) to TypeSafe and are billed to your key.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 1f8dd27f02fd](https://github.com/aoprisan/roc-jev/tree/1f8dd27f02fdca4ee0a0deac433c613c2ef82588). Inspected the README, LICENSE, CHANGELOG and `src/` at the pinned commit; nothing was compiled or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
