# jev-client (Ruby)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Ruby client for TypeSafe's System One API that asks Jev to score a question (noul) or pick from named options (choice) using JSON data and optional images.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/maokomioko/jev-client) |
| Maintainer | [maokomioko](https://github.com/maokomioko). Independently curated. |
| Format | Ruby gem, requires Ruby 4.0+ |
| Requirements | Ruby 4.0+; a TYPESAFE_API_KEY. |
| License | **Unspecified**: no LICENSE file at the reviewed commit; the gemspec declares a Nonstandard license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [lib/jev/client.rb](https://github.com/maokomioko/jev-client/blob/1989410f54ee380a2c22ae0612cf7aa92b33b4d5/lib/jev/client.rb) at the pinned commit. |

## When to use

- You write Ruby and want a small client for Jev noul and choice questions.

## How it works

lib/jev/client.rb sends state and named questions to `https://api.typesafe.ai` and returns the answers, such as a noul probability or a chosen option. Integration evidence: [lib/jev/client.rb](https://github.com/maokomioko/jev-client/blob/1989410f54ee380a2c22ae0612cf7aa92b33b4d5/lib/jev/client.rb) at the pinned commit.

## Get started

```sh
bundle add jev-client
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/maokomioko/jev-client/blob/1989410f54ee380a2c22ae0612cf7aa92b33b4d5/README.md)
- Jev integration: [lib/jev/client.rb](https://github.com/maokomioko/jev-client/blob/1989410f54ee380a2c22ae0612cf7aa92b33b4d5/lib/jev/client.rb)

## Limits and data handling

No LICENSE file at the reviewed commit, and the gemspec declares a Nonstandard license, so reuse terms are unverified. Data sent for evaluation goes to TypeSafe, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit 1989410f54ee](https://github.com/maokomioko/jev-client/tree/1989410f54ee380a2c22ae0612cf7aa92b33b4d5). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
