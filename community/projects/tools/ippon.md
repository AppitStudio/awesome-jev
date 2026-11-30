# ippon by Sqwish Labs (local runtime for open decision models on Apple-silicon Macs, with a System One-compatible endpoint)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Runs open decision models (text, image, audio and video) locally on Apple-silicon Macs without PyTorch, text generation or a cloud API, including Sqwish's own Kettei Core and Kettei Dot and builds of other labs' decision models. It answers Noul, Choice and Score questions from the CLI, a Python `Decider` or a local server that also accepts TypeSafe's `POST /v1/systemone` format, so code written for the Jev API can be pointed at `http://127.0.0.1:8000`. Speed and accuracy comparisons against Ollama, oMLX, llama.cpp and the creators' code are the maintainer's own benchmarks. Independent of TypeSafe; it does not run Jev itself.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sqwishai/ippon) |
| Maintainer | [Sqwish Labs](https://github.com/sqwishai). Independently curated. |
| Format | Python 3.11+ package and CLI with a native (Rust) core |
| Requirements | An Apple-silicon Mac with Python 3.11+; disk and memory for the chosen model (several GB). |
| License | [Apache-2.0 (code; model weights keep their creators' licences)](https://github.com/sqwishai/ippon/blob/af6064b75815cb868c740b9597ec5861daf57863/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/ippon/decide_api.py`](https://github.com/sqwishai/ippon/blob/af6064b75815cb868c740b9597ec5861daf57863/src/ippon/decide_api.py) at the pinned commit. |

## When to use

- Mac developers who want to prototype System One-style decisions offline or keep data on the machine.
- Mismatch: running Jev itself; ippon serves other open models through a compatible API, and answers will differ from Jev.

## How it works

`src/ippon/decide_api.py` converts requests to and from the System One shape (`state` + typed `questions`) so the local server can answer TypeSafe-SDK clients; the SDK's `base_url` is set to the local server. Integration evidence: [`src/ippon/decide_api.py`](https://github.com/sqwishai/ippon/blob/af6064b75815cb868c740b9597ec5861daf57863/src/ippon/decide_api.py).

## Get started

Install from PyPI, pull a model with `ippon setup`, then ask a question or serve it.

```sh
pip install ippon
ippon setup kettei-core:q8
ippon decide kettei-core:q8 '{"state":"Charged twice, please refund.","questions":{"refund":{"type":"noul","instructions":"Is the customer asking for a refund?"}}}'
ippon serve kettei-core:q8 --port 8000   # POST /v1/systemone
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks and method: [github.com/sqwishai/ippon/blob/main/docs/benchmarks.md](https://github.com/sqwishai/ippon/blob/main/docs/benchmarks.md)

## Limits and data handling

Inference stays on your Mac. Weights keep their creators' licences (the README notes one family is non-commercial); larger Kettei models are offered separately on the maintainer's paid console. Benchmarks are self-reported.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit af6064b75815](https://github.com/sqwishai/ippon/tree/af6064b75815cb868c740b9597ec5861daf57863). Inspected the README, LICENSE and `src/ippon/decide_api.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
