# Ibid by RaYYeR (Hacksgiving voice agent that keeps every story elders tell, footnoted against the public record; Jev decides merges and verdicts)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Fly.io Hacksgiving 2026 project: a family records calls with its elders, and Ibid keeps every telling of every story, footnoted against public records (for example ERA5 weather for a remembered snowstorm) without ever correcting anyone; when two relatives disagree, both versions stay. Ollama Cloud runs the voice; Jev decides whether a new story is a retelling, which research route to take and a verdict on each piece of evidence, acting only above set confidence. The demo family is fictional; the README says the live deployment had not been verified yet.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RaYYeR220/ibid) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/RaYYeR220/ibid#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build; you run it on your own Fly.io Sprite with Sprites connectors (Ollama Cloud, TypeSafe, Pinecone, Box and others). Checked 2026-11-29. |
| Jev evidence | [`src/ibid/providers/jev.py`](https://github.com/RaYYeR220/ibid/blob/489c4046284192a9d9cbe8122db9cf4e29e89029/src/ibid/providers/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [RaYYeR](https://github.com/RaYYeR220). Independently curated. |
| Format | Python (FastAPI) on Fly.io Sprites |
| Platform and availability | Web app and voice calls on one Fly.io Sprite. |
| Jev's role | Jev decides retelling vs new story, research routes and evidence verdicts; code acts on confidence thresholds. |
| Requirements | A Fly.io Sprite with Sprites connectors for TypeSafe, Ollama Cloud, Pinecone and Box (plus optional Apify, ElevenLabs). |
| License | [MIT](https://github.com/RaYYeR220/ibid/blob/489c4046284192a9d9cbe8122db9cf4e29e89029/LICENSE) |

## When to use

- Families or oral-history projects wanting stories kept with sources.
- Mismatch: fact-checking that corrects people; Ibid deliberately never does.

## How it works

`src/ibid/providers/jev.py` posts story and evidence questions to the TypeSafe connector at `/v1/systemone` through the Sprites gateway and records each call in a `decisions` table. Integration evidence: [`src/ibid/providers/jev.py`](https://github.com/RaYYeR220/ibid/blob/489c4046284192a9d9cbe8122db9cf4e29e89029/src/ibid/providers/jev.py).

## Get started

Follow the deploy README to run Ibid on your own Sprite.

```sh
git clone https://github.com/RaYYeR220/ibid && cd ibid
# see deploy/README.md to set up Sprites connectors and deploy
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture: [github.com/RaYYeR220/ibid/blob/main/docs/ARCHITECTURE.md](https://github.com/RaYYeR220/ibid/blob/main/docs/ARCHITECTURE.md)

## Limits and data handling

Call transcripts and claims go to Ollama Cloud, TypeSafe and research sources through the gateway. Live status was pending at review.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 489c40462841](https://github.com/RaYYeR220/ibid/tree/489c4046284192a9d9cbe8122db9cf4e29e89029). Inspected the README, LICENSE and `src/ibid/providers/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
