# typesafe-system-one by Nichiya Oba (an unofficial Ruby gem for the System One API, modelled on the official Python SDK)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An unofficial, experimental Ruby client for TypeSafe's System One API, published on RubyGems as `typesafe-system-one` (0.1.0). One `client.ask` call sends a state and named choice, score, noul and box questions and returns typed answers; it supports image input, configurable base URL, model and timeout, and raises clear errors such as an empty API key before anything is sent. Not affiliated with TypeSafe.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/NichiyaOba/typesafe-sdk-ruby) |
| Maintainer | [Nichiya Oba](https://github.com/NichiyaOba). Independently curated. |
| Format | Ruby gem (`typesafe-system-one` 0.1.0 on RubyGems), Ruby 3.3+, Faraday 2 |
| Requirements | Ruby 3.3+ and a TypeSafe API key (`TYPESAFE_API_KEY`). |
| License | [MIT](https://github.com/NichiyaOba/typesafe-sdk-ruby/blob/e04802522dc203d7660586bdfdceb73d33451801/LICENSE.txt) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/typesafe/system_one/client.rb`](https://github.com/NichiyaOba/typesafe-sdk-ruby/blob/e04802522dc203d7660586bdfdceb73d33451801/lib/typesafe/system_one/client.rb) at the pinned commit. |

## When to use

- Ruby and Rails developers who want typed Jev answers without writing HTTP code.
- Mismatch: teams needing an official, supported SDK; the API surface may change before 1.0.

## How it works

`lib/typesafe/system_one/client.rb` posts the state and questions to `https://api.typesafe.ai/v1/systemone` (default model `jev-latest`) over Faraday and maps the response into answer objects for choice, score, noul and box. Integration evidence: [`lib/typesafe/system_one/client.rb`](https://github.com/NichiyaOba/typesafe-sdk-ruby/blob/e04802522dc203d7660586bdfdceb73d33451801/lib/typesafe/system_one/client.rb).

## Get started

Add the gem and make one call.

```sh
gem install typesafe-system-one
export TYPESAFE_API_KEY=...
ruby -e 'require "typesafe/system_one"; c = TypeSafe::SystemOne::Client.new; p c.ask(state: "I was charged twice", questions: { urgent: TypeSafe::SystemOne::Questions::Noul.new(instructions: "Is this urgent?") })'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- RubyGems page: [rubygems.org/gems/typesafe-system-one](https://rubygems.org/gems/typesafe-system-one)
- Changelog: [github.com/NichiyaOba/typesafe-sdk-ruby/blob/e04802522dc203d7660586bdfdceb73d33451801/CHANGELOG.md](https://github.com/NichiyaOba/typesafe-sdk-ruby/blob/e04802522dc203d7660586bdfdceb73d33451801/CHANGELOG.md)

## Limits and data handling

State and questions go to TypeSafe with your key. Experimental 0.1.0 release. The catalog also lists other community Ruby clients; compare before choosing.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit e04802522dc2](https://github.com/NichiyaOba/typesafe-sdk-ruby/tree/e04802522dc203d7660586bdfdceb73d33451801). Inspected the README, LICENSE and `lib/typesafe/system_one/client.rb` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
