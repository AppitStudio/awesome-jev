# D-means

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Python text-clustering library that uses Jev or another decision model to reassign ambiguous texts near cluster boundaries.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gogoymh/d-means) |
| Maintainer | [gogoymh](https://github.com/gogoymh). Independently curated. |
| Format | Python library |
| Requirements | Python 3.10+, uv and precomputed text embeddings; OPENROUTER_API_KEY for Jev through OpenRouter. |
| License | [MIT](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [dmeans/deciders.py](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/dmeans/deciders.py), [dmeans/dmeans.py](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/dmeans/dmeans.py) at the pinned commit. |

## When to use

- You cluster support messages, questions or documents and want to refine uncertain assignments.
- You want to compare Jev with other decision models on the same clustering task.

## How it works

A clustering backbone, K-means by default, groups embedding vectors. The library then sends texts near boundaries to a decision model along with descriptions of the groups and an instruction defining similarity. Jev is one supported decision model; the default quick-start example uses Cloudflare Clef. Integration evidence: [dmeans/deciders.py](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/dmeans/deciders.py), [dmeans/dmeans.py](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/dmeans/dmeans.py) at the pinned commit.

## Get started

From a checkout, install dependencies and set your OpenRouter key in the environment:

```sh
uv sync
```

Provide your texts and matching embeddings. The following uses Jev and may incur OpenRouter charges:

```python
from dmeans import DMeans
from dmeans.deciders import Decisions

model = DMeans(k=6, decider=Decisions("typesafe/jev-1.14", cache="answers.jsonl.gz"),
               about="the customer's banking issue")
labels = model.fit(embeddings, texts)
print(model.report)
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/README.md)
- dmeans/dmeans.py: [dmeans/dmeans.py](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/dmeans/dmeans.py)
- tests: [tests](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/tests)
- Jev integration: [dmeans/deciders.py](https://github.com/gogoymh/d-means/blob/618eb42d96ab94ebba526b319ff0b6ac6721e46a/dmeans/deciders.py)

## Limits and data handling

Requires readable text and embeddings. By default, about 30% of points receive additional model calls, and selected texts are sent to the configured provider. A local cache stores answers. The default strategy adjusts boundaries rather than merging split categories; benchmark results are upstream reports.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit 618eb42d96ab](https://github.com/gogoymh/d-means/tree/618eb42d96ab94ebba526b319ff0b6ac6721e46a). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
