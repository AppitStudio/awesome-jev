# System One for Blood

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Client library for the Blood language that sends text and image questions to Jev or compatible System One models and returns typed answers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Hudger/system-one) |
| Maintainer | [Hudger](https://github.com/Hudger). Independently curated. |
| Format | Blood library with native curl transport |
| Requirements | Blood 0.0.26, Clang 16+ and curl 7.83+; Node.js 24+ for integration tests; a provider API key for live requests. |
| License | [MIT](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [core/client.blood](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/core/client.blood), [docs/api.md](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/docs/api.md) at the pinned commit. |

## When to use

- You write Blood programs and need typed decision-model calls.
- You want one client interface for several System One providers, including Jev.

## How it works

A request builder combines Noul, Choice, Score and Box questions about the same text or image. The client can call TypeSafe directly, OpenRouter, Liquid or a custom server. It returns typed probabilities, labels, scores and bounding boxes, and treats refusals or missing answers as errors. Integration evidence: [core/client.blood](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/core/client.blood), [docs/api.md](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/docs/api.md) at the pinned commit.

## Get started

Build the example and run its offline tests:

```sh
git clone https://github.com/Hudger/system-one.git
cd system-one
blood pkg fetch
mkdir -p target
blood build example.main --dev -o target/demo
node --test tests/curl.test.mjs
```

For a live request, set `SYSTEM_ONE_KEY`, `SYSTEM_ONE_URL=https://openrouter.ai/api/v1/decisions` and `SYSTEM_ONE_MODEL=typesafe/jev-1.16`, then run target/demo. Live requests may incur charges; the tests use a local HTTP server.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/README.md)
- examples/main.blood: [examples/main.blood](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/examples/main.blood)
- Jev integration: [core/client.blood](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/core/client.blood)
- Jev integration: [docs/api.md](https://github.com/Hudger/system-one/blob/58c38c79d11b4bafc8681792d7767a0442be3560/docs/api.md)

## Limits and data handling

Requires an early Blood release. A model can return a bounding box for an absent object; check presence first. Text and images are sent to the configured provider, and API keys should remain on the server.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 58c38c79d11b](https://github.com/Hudger/system-one/tree/58c38c79d11b4bafc8681792d7767a0442be3560). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
