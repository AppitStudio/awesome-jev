# openjev-qwen4

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Standalone open-source System 1 decision model and pure C++20/CUDA inference engine for Qwen4-35B-A3B (`output_tokens = 0`) exposing Jev-compatible `/v1/systemone` and `/v1/decisions` endpoints.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tu95/openjev-qwen4) |
| Maintainer | [tu95](https://github.com/tu95). Independently curated. |
| Format | C++20/CUDA inference engine & calibrated model (MIT) |
| Requirements | NVIDIA GPU with CUDA toolkit, C++20 compiler (`Makefile`), Qwen4-35B-A3B-NVFP4 base weights, and the trained BF16 LoRA/readout adapter. |
| License | [MIT](https://github.com/tu95/openjev-qwen4/blob/7c4da9a554d8188f0416f5293a23e9f7b4bac98e/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`cpp/src/openjev_server.cpp`](https://github.com/tu95/openjev-qwen4/blob/7c4da9a554d8188f0416f5293a23e9f7b4bac98e/cpp/src/openjev_server.cpp) at the pinned commit. |

## When to use

- You want a high-throughput, self-hosted C++20/CUDA server that implements TypeSafe Jev's `/v1/systemone` and OpenAI/OpenJev `/v1/decisions` wire protocols with zero autoregressive output tokens.
- You are researching zero-NVFP4-loss MoE adaptation for calibrated single-pass decision models.

## How it works

Keeps all NVFP4 routed MoE experts untouched while applying BF16 non-expert LoRA and a 255-row BF16 option-code readout residual; `cpp/src/openjev_server.cpp` and `cpp/src/openjev_protocol.cpp` serve batched `choice`, `noul`, and `score` requests on `POST /v1/systemone` and `POST /v1/decisions`. Integration evidence: [`cpp/src/openjev_server.cpp`](https://github.com/tu95/openjev-qwen4/blob/7c4da9a554d8188f0416f5293a23e9f7b4bac98e/cpp/src/openjev_server.cpp).

## Get started

```sh
git clone https://github.com/tu95/openjev-qwen4.git
cd openjev-qwen4
make
# Configure weights and launch with ./serve-openjev.sh
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/tu95/openjev-qwen4/blob/7c4da9a554d8188f0416f5293a23e9f7b4bac98e/cpp/src/openjev_server.cpp](https://github.com/tu95/openjev-qwen4/blob/7c4da9a554d8188f0416f5293a23e9f7b4bac98e/cpp/src/openjev_server.cpp)
- Project README: [github.com/tu95/openjev-qwen4/blob/7c4da9a554d8188f0416f5293a23e9f7b4bac98e/README.md](https://github.com/tu95/openjev-qwen4/blob/7c4da9a554d8188f0416f5293a23e9f7b4bac98e/README.md)

## Limits and data handling

Independent open-source System One engine on Qwen4-35B-A3B, not TypeSafe's Jev weights; requires compatible CUDA GPU hardware and model weights. Build, inference, and author claims were not executed on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 7c4da9a554d8](https://github.com/tu95/openjev-qwen4/tree/7c4da9a554d8188f0416f5293a23e9f7b4bac98e). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
