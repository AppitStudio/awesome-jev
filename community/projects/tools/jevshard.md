# jevshard by Alex Lindstrom (Go library that asks Jev one typed question of a text too long for one call and merges the shards' answers by a rule you choose)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Go library for texts longer than Jev's request limit. It cuts the text on paragraph, then sentence, boundaries, asks every shard the same Noul, Choice or Score question in parallel, and merges the answers by a rule you pick (all yes, any yes, N yes, majority; max or mean for Choice and Score). `AskSet` asks several named questions of each shard in one call. A failed shard can go to a fallback asker; otherwise the error is returned and nothing is guessed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/alexlyee/jevshard) |
| Maintainer | [Alex Lindstrom (alexlyee)](https://github.com/alexlyee). Independently curated. |
| Format | Go library (`go get github.com/alexlyee/jevshard`) |
| Requirements | Go; a TypeSafe API key. |
| License | [MIT OR Apache-2.0](https://github.com/alexlyee/jevshard/blob/0d5b9c951cc5ac8aedc1dbeb0f8aaa2192fd2f86/LICENSE-MIT) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jevshard.go`](https://github.com/alexlyee/jevshard/blob/0d5b9c951cc5ac8aedc1dbeb0f8aaa2192fd2f86/jevshard.go) at the pinned commit. |

## When to use

- Go developers asking yes/no, choice or score questions of contracts, logs or other long texts.
- Mismatch: JSON or array state; it only shards strings.

## How it works

`jevshard.go` shards the text and merges the answers; `jev.go` posts each shard to `https://api.typesafe.ai/v1/systemone` (`jev-latest` unless `Model` is set). Integration evidence: [`jevshard.go`](https://github.com/alexlyee/jevshard/blob/0d5b9c951cc5ac8aedc1dbeb0f8aaa2192fd2f86/jevshard.go).

## Get started

Add the module and ask one question across a long document.

```sh
go get github.com/alexlyee/jevshard
# jev := &jevshard.Jev{Key: os.Getenv("TYPESAFE_API_KEY")}
# jevshard.Ask(ctx, text, q, jev.Ask, jevshard.Config{Coalesce: jevshard.AnyYes})
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Merging rules (README): [github.com/alexlyee/jevshard#merging](https://github.com/alexlyee/jevshard#merging)

## Limits and data handling

Every shard is sent to TypeSafe, so cost grows with the number of shards. Shard size is a four-bytes-a-token estimate; CJK text needs a smaller shard size. No retries on errors, 429 included.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 0d5b9c951cc5](https://github.com/alexlyee/jevshard/tree/0d5b9c951cc5ac8aedc1dbeb0f8aaa2192fd2f86). Inspected the README, LICENSE and `jevshard.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
