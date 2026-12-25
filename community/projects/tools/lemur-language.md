# Lemur language

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Python tool that uses TypeSafe Jev on video frames and spectrogram pictures to label what lemurs are doing, match their calls, and predict their next behavior.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shakstzy/lemur-language) |
| Maintainer | [shakstzy](https://github.com/shakstzy). Independently curated. |
| Format | Python package and CLI (MIT) |
| Requirements | Python 3.11+, ffmpeg, and a TypeSafe API key (`TYPESAFE_API_KEY`). |
| License | [MIT](https://github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lemurlang/jev.py`](https://github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/lemurlang/jev.py) at the pinned commit. |

## When to use

- You want to see Jev image questions applied to animal behavior video.
- You want a pipeline that checks next-step predictions against what actually happened.

## How it works

Video is cut into steps of a few seconds. Jev receives three frames per step and picks the lemur's behavior; sounds are drawn as spectrogram pictures and Jev judges whether each is an animal call and which call it matches. Jev also predicts the next step's behavior, and the tool compares predictions with what followed and with a 'same as now' baseline. Integration evidence: [`lemurlang/jev.py`](https://github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/lemurlang/jev.py).

## Get started

```sh
pip install .
export TYPESAFE_API_KEY=your-key
lemurlang watch my-lemurs.mp4
lemurlang report
```

Live runs send pictures to TypeSafe and may incur charges. Not run on the review host.

## Examples and demos

- Jev client: [github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/lemurlang/jev.py](https://github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/lemurlang/jev.py)
- Sample sources: [github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/samples/sources.csv](https://github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/samples/sources.csv)
- Project README: [github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/README.md](https://github.com/shakstzy/lemur-language/blob/5d3bbc8dbbc4f230963896548af44876737e8028/README.md)

## Limits and data handling

Early results on three short open recordings. The README reports next-step prediction at 69%, not better than guessing 'same as now' (72%), and hand labels were made by an AI assistant rather than a lemur expert. Frames and spectrograms are sent to TypeSafe.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit 5d3bbc8dbbc4](https://github.com/shakstzy/lemur-language/tree/5d3bbc8dbbc4f230963896548af44876737e8028). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
