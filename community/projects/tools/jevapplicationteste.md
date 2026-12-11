# JevApplicationTeste by Gabriel Lacerda (a Portuguese-language ASP.NET Core lab for calling Jev over HTTP from C#: classify a support ticket's category and priority)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A small .NET 10 Web API, documented in Portuguese, for learning to call Jev from C#. `POST /chamados/classificar` takes a ticket description; Jev picks a category and a priority with probabilities and confidence, a local rule maps the category to a team, and anything below 0.8 confidence (or category `outros`, priority `indefinida`) is flagged for human review. It starts in a mock mode that returns a fixed fixture with no key, then switches to live calls once a key is stored in user-secrets. CI builds it and runs HTTP tests of the mock mode; it doesn't route real tickets.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/GabrielMorais99/JevApplicationTeste) |
| Maintainer | [Gabriel Lacerda (GabrielMorais99)](https://github.com/GabrielMorais99). Independently curated. |
| Format | C# / ASP.NET Core (.NET 10) Web API lab |
| Requirements | .NET 10 SDK; a TypeSafe API key for live mode (stored with `dotnet user-secrets`). |
| License | [MIT](https://github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/JevApplicationTeste.Api/Services/JevClient.cs`](https://github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/src/JevApplicationTeste.Api/Services/JevClient.cs) at the pinned commit. |

## When to use

- C# developers who want a minimal, readable example of calling Jev's System One endpoint and handling confidence.
- Mismatch: production ticket routing; there's no auth, storage or retry, and the README is in Portuguese.

## How it works

`JevClient.cs` posts to `https://api.typesafe.ai/v1/systemone` with a Bearer key and the configurable model `jev-latest`, sending choice questions for category and priority; `ClassificacaoService` applies the team mapping and the review rule. Integration evidence: [`src/JevApplicationTeste.Api/Services/JevClient.cs`](https://github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/src/JevApplicationTeste.Api/Services/JevClient.cs).

## Get started

Run it in mock mode first, then add a key to user-secrets and turn mock mode off.

```sh
git clone https://github.com/GabrielMorais99/JevApplicationTeste.git && cd JevApplicationTeste
dotnet run --project src/JevApplicationTeste.Api
# live: dotnet user-secrets set "Jev:ApiKey" "<key>" --project src/JevApplicationTeste.Api
#       dotnet user-secrets set "Jev:UseMock" "false" --project src/JevApplicationTeste.Api
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (Portuguese walkthrough): [github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/README.md](https://github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/README.md)
- HTTP requests file: [github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/JevApplicationTeste.http](https://github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/JevApplicationTeste.http)
- Smoke test: [github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/tests/smoke.py](https://github.com/GabrielMorais99/JevApplicationTeste/blob/d66e32eb75124faee31a5f64705c38247c4ca61c/tests/smoke.py)

## Limits and data handling

Ticket text goes to TypeSafe in live mode. The 0.8 threshold is illustrative. The author notes live mode was not exercised when the lab was created; CI covers only the mock mode.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit d66e32eb7512](https://github.com/GabrielMorais99/JevApplicationTeste/tree/d66e32eb75124faee31a5f64705c38247c4ca61c). Inspected the README, LICENSE and `src/JevApplicationTeste.Api/Services/JevClient.cs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
