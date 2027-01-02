# Solon

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Clojure codebase policy engine that combines static analysis with Jev judgments to check architectural and documentation rules.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/thomascothran/solon) |
| Maintainer | [thomascothran](https://github.com/thomascothran). Independently curated. |
| Format | Babashka and Clojure CLI |
| Requirements | Babashka or JVM Clojure and Git; TYPESAFE_API_KEY or OPENROUTER_API_KEY for live checks. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/tech/thomascothran/solon/api.clj](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/src/tech/thomascothran/solon/api.clj), [src/tech/thomascothran/solon/core/decisions.cljc](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/src/tech/thomascothran/solon/core/decisions.cljc) at the pinned commit. |

## When to use

- You want to enforce semantic coding rules in reviews, pre-commit hooks or CI.
- You want to check whether documentation agrees with the code it describes.

## How it works

Rules in solon.edn select files, functions or symbols and attach Noul, Choice or Score questions with warning and failure thresholds. Solon evaluates them through TypeSafe or OpenRouter, alongside deterministic graph checks, and can cache results on disk. Reports can be emitted as Markdown, JSON, EDN or SARIF. Integration evidence: [src/tech/thomascothran/solon/api.clj](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/src/tech/thomascothran/solon/api.clj), [src/tech/thomascothran/solon/core/decisions.cljc](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/src/tech/thomascothran/solon/core/decisions.cljc) at the pinned commit.

## Get started

From a checkout of the Solon repository, preview matched files or run synthetic mock responses without calling a model:

```sh
bb solon --root examples/basic --dry-run
bb solon --root examples/basic --mock-responses examples/basic/mock-responses.edn
```

For a live check, write a solon.edn policy, set TYPESAFE_API_KEY and run the following command. Selected source code and context documents are sent to TypeSafe, and calls may incur charges.

```sh
bb solon --root . --provider typesafe
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/README.md)
- examples/basic/solon.edn: [examples/basic/solon.edn](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/examples/basic/solon.edn)
- test/tech/thomascothran/solon/core/decisions_test.clj: [test/tech/thomascothran/solon/core/decisions_test.clj](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/test/tech/thomascothran/solon/core/decisions_test.clj)
- Jev integration: [src/tech/thomascothran/solon/api.clj](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/src/tech/thomascothran/solon/api.clj)
- Jev integration: [src/tech/thomascothran/solon/core/decisions.cljc](https://github.com/thomascothran/solon/blob/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71/src/tech/thomascothran/solon/core/decisions.cljc)

## Limits and data handling

Thresholds need calibration for each codebase; model judgments are not formal proofs. Failures exit with code 1, while configuration or runtime errors exit with code 2. Git-scoped checks and hooks send the corresponding selected code to the configured provider.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit ee654d6e98c7](https://github.com/thomascothran/solon/tree/ee654d6e98c7c34e0fb5374da020bdfdbdaeaf55d27c52076cef2238c8a8fc71). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
