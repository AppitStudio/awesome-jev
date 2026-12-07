# mildly-sure-jev by Carl Kho (a Rust port of Nokia's AnyJev readout that gets Jev-style yes/no, choice and score probabilities from a local model server; does not call TypeSafe)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A small Rust CLI and library that asks a model you already serve (llama.cpp's llama-server, vLLM or LM Studio, through the OpenAI-style chat endpoint) one typed question and returns a probability for each answer from next-token log-probabilities, with no generation or parsing. It ports AnyJev from Nokia Applied Research word for word (same prompts, corrections and defaults) without Python. It can also stand in front of llama-server as a server speaking Jev's `/v1/systemone` wire format, and includes a benchmark on BoolQ and MMLU. Formerly anyjev-rs. Not affiliated with TypeSafe or Nokia.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lowattnspan/mildly-sure-jev) |
| Maintainer | [Carl Kho (lowattnspan)](https://github.com/lowattnspan). Independently curated. |
| Format | Rust CLI and library (built from source) |
| Requirements | Rust toolchain to build, and a local OpenAI-compatible model server that returns log-probabilities. No TypeSafe key. |
| License | [Apache-2.0](https://github.com/lowattnspan/mildly-sure-jev/blob/c8219c4a6460317409bc54abf6c59cc4aa37e008/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lib.rs`](https://github.com/lowattnspan/mildly-sure-jev/blob/c8219c4a6460317409bc54abf6c59cc4aa37e008/src/lib.rs) at the pinned commit. |

## When to use

- People running local models who want Jev-style typed probabilities without sending data to a hosted API.
- Mismatch: TypeSafe Jev itself; answers come from whatever local model you serve and inherit its quality.

## How it works

`src/lib.rs` sends the state and one question to your server's chat endpoint, reads the log-probabilities of the answer labels (A, B, C or Yes/No), applies AnyJev's corrections and returns calibrated probabilities; `src/serve.rs` exposes the same as a `/v1/systemone`-shaped endpoint. It never contacts TypeSafe. Integration evidence: [`src/lib.rs`](https://github.com/lowattnspan/mildly-sure-jev/blob/c8219c4a6460317409bc54abf6c59cc4aa37e008/src/lib.rs).

## Get started

Build the release binary and point it at your running model server.

```sh
git clone https://github.com/lowattnspan/mildly-sure-jev.git && cd mildly-sure-jev
cargo build --release
./target/release/mildly-sure-jev ask --base http://127.0.0.1:8080/v1 --state "From: Dana. Can you confirm Friday at 3?" --noul "Does this email need a reply?"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark: [github.com/lowattnspan/mildly-sure-jev/tree/c8219c4a6460317409bc54abf6c59cc4aa37e008/bench](https://github.com/lowattnspan/mildly-sure-jev/tree/c8219c4a6460317409bc54abf6c59cc4aa37e008/bench)
- Upstream AnyJev: [github.com/nokia-applied-research/AnyJev](https://github.com/nokia-applied-research/AnyJev)

## Limits and data handling

Nothing leaves your machine beyond your own model server. Calibration depends on the local model; the maintainer's published results use refusal-edited (uncensored) Qwen models, one of them their own release. Not on crates.io when checked.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit c8219c4a6460](https://github.com/lowattnspan/mildly-sure-jev/tree/c8219c4a6460317409bc54abf6c59cc4aa37e008). Inspected the README, LICENSE and `src/lib.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
