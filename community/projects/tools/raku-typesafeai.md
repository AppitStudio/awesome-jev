# WWW::TypeSafeAI

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Raku client for the TypeSafe System One API, supporting Choice, Noul, Score and image Box questions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/antononcube/Raku-WWW-TypeSafeAI) |
| Maintainer | [antononcube](https://github.com/antononcube). Independently curated. |
| Format | Raku library |
| Requirements | Raku; zef; HTTP::Tiny 0.2.5+ and JSON::Fast 0.17+; a TypeSafe API key or a compatible local server. |
| License | [Artistic-2.0](https://github.com/antononcube/Raku-WWW-TypeSafeAI/blob/92b6aeb605e1df183dd693b4d43d46f838e248d9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [lib/WWW/TypeSafeAI.rakumod](https://github.com/antononcube/Raku-WWW-TypeSafeAI/blob/92b6aeb605e1df183dd693b4d43d46f838e248d9/lib/WWW/TypeSafeAI.rakumod) at the pinned commit. |

## When to use

- You write Raku and need a native TypeSafe client.
- You want the same Raku code to call TypeSafe or a compatible local endpoint.

## How it works

The module builds named questions and posts them with the state to `https://api.typesafe.ai/v1/systemone`, using jev-latest by default. Callers can request the full response, including model and usage, or only the primary answer values. A custom base URL can point the client to a compatible local server. Integration evidence: [lib/WWW/TypeSafeAI.rakumod](https://github.com/antononcube/Raku-WWW-TypeSafeAI/blob/92b6aeb605e1df183dd693b4d43d46f838e248d9/lib/WWW/TypeSafeAI.rakumod) at the pinned commit.

## Get started

Install from a checkout:

```sh
git clone https://github.com/antononcube/Raku-WWW-TypeSafeAI.git
cd Raku-WWW-TypeSafeAI
zef install .
export TYPESAFE_API_KEY=your_key_here
```

In a Raku program, ask a single question:

```raku
use WWW::TypeSafeAI;
say typesafe-noul('Please refund the duplicate charge.',
    'Does the customer ask for a refund?');
```

Live requests may incur charges. The question constructors can be used without credentials.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/antononcube/Raku-WWW-TypeSafeAI/blob/92b6aeb605e1df183dd693b4d43d46f838e248d9/README.md)
- Jev integration: [lib/WWW/TypeSafeAI.rakumod](https://github.com/antononcube/Raku-WWW-TypeSafeAI/blob/92b6aeb605e1df183dd693b4d43d46f838e248d9/lib/WWW/TypeSafeAI.rakumod)

## Limits and data handling

Early release (version 0.0.1). The README's first example targets a local model; results from local models are separate from TypeSafe's API. State, questions and any attached images are sent to the configured endpoint. Convenience functions return only the primary value unless the full-response format is requested.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 92b6aeb605e1](https://github.com/antononcube/Raku-WWW-TypeSafeAI/tree/92b6aeb605e1df183dd693b4d43d46f838e248d9). Inspected the upstream README, LICENSE (Artistic-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
