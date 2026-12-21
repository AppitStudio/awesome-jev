# tdk-decisiond

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Lets coding agents ask a decision model such as Jev for typed judgments through a local broker that keeps provider keys in an encrypted vault, so the agent never reads the API key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vinhltt/tdk-decisions) |
| Maintainer | [vinhltt](https://github.com/vinhltt). Independently curated. |
| Format | C# CLI client and key-holding broker (MIT) |
| Requirements | .NET toolchain to build from source; a TypeSafe or other supported provider key. |
| License | [MIT](https://github.com/vinhltt/tdk-decisions/blob/420e895c9e38363201033e36d851c5ac425ebcfe/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/Tdkd.Client/Providers/TypeSafeAdapter.cs`](https://github.com/vinhltt/tdk-decisions/blob/420e895c9e38363201033e36d851c5ac425ebcfe/src/Tdkd.Client/Providers/TypeSafeAdapter.cs) at the pinned commit. |

## When to use

- You run coding agents and want them to call Jev without the key being in the agent's environment.
- You want daily request budgets per profile and provider on decision-model calls.

## How it works

`tdkd` is a key-less client; `tdkd-broker` stores keys in an encrypted vault, adds the right key to each request and forwards it. TypeSafe routes include `POST https://api.typesafe.ai/v1/systemone` and `GET /v1/models`; OpenRouter and other providers are also supported. Integration evidence: [`src/Tdkd.Client/Providers/TypeSafeAdapter.cs`](https://github.com/vinhltt/tdk-decisions/blob/420e895c9e38363201033e36d851c5ac425ebcfe/src/Tdkd.Client/Providers/TypeSafeAdapter.cs).

## Get started

The README says no release was published at review time, so build from source (Linux x64/arm64 are the best-documented targets), then set up the vault and unlock the broker.

```sh
git clone https://github.com/vinhltt/tdk-decisions.git
cd tdk-decisions
# see README "Build from source", then:
tdkd-broker setup
tdkd is --question 'Is 17 a prime number?'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/vinhltt/tdk-decisions/blob/420e895c9e38363201033e36d851c5ac425ebcfe/src/Tdkd.Client/Providers/TypeSafeAdapter.cs](https://github.com/vinhltt/tdk-decisions/blob/420e895c9e38363201033e36d851c5ac425ebcfe/src/Tdkd.Client/Providers/TypeSafeAdapter.cs)
- Project README: [github.com/vinhltt/tdk-decisions/blob/420e895c9e38363201033e36d851c5ac425ebcfe/README.md](https://github.com/vinhltt/tdk-decisions/blob/420e895c9e38363201033e36d851c5ac425ebcfe/README.md)

## Limits and data handling

Protection depends on how the broker runs and is weaker on macOS and Windows per the project's own threat model. Requests go to the provider you configure and are billed there.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit 420e895c9e38](https://github.com/vinhltt/tdk-decisions/tree/420e895c9e38363201033e36d851c5ac425ebcfe). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
