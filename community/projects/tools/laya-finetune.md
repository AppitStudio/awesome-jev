# Laya Finetune by Alejandro Zarate (fine-tune the open Laya System One model for one task, with Jev as an optional teacher)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

CLI and Python API (`layaft`) that turns Laya, the open System One reproduction, into a specialist for one typed-decision task described in a YAML file. Any LLM writes cases that are labelled by construction, a second LLM from another family drops the ones it disagrees with, then Laya is trained with RLCD and per-question-type calibration and its context is grown up to 32k tokens; the result is measured on a hand-written test set. Jev is the optional teacher during training: when a TypeSafe or OpenRouter key is set, Jev answers the generated cases (cached, with the spend printed); without one the smoothed labels are used. The README compares Jev 1.13 with Laya honestly: Jev is more accurate out of the box, Laya is local and cheap after fine-tuning.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zamax14/Laya-Finetune) |
| Maintainer | [Alejandro Zarate (zamax14)](https://github.com/zamax14). Independently curated. |
| Format | Python package + CLI (`pip install laya-finetune`) |
| Requirements | Python 3.10+; an NVIDIA GPU for training and evaluation (the `test` profile fits in 3 GB); an LLM backend for data generation (Ollama, OpenRouter, OpenAI or any OpenAI-compatible server); optional TypeSafe or OpenRouter key for the Jev teacher. |
| License | [MIT](https://github.com/zamax14/Laya-Finetune/blob/6d144832e3ab2ceed7505829f5d009de753bf57e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`layaft/teachers.py`](https://github.com/zamax14/Laya-Finetune/blob/6d144832e3ab2ceed7505829f5d009de753bf57e/layaft/teachers.py) at the pinned commit. |

## When to use

- Teams that want a local, millisecond-latency decision model for one narrow task and can use Jev to teach it.
- Mismatch: if you just need hosted typed decisions, call Jev directly; this is a training pipeline that needs a GPU.

## How it works

`layaft/teachers.py` defines `JevTeacher`: with `TYPESAFE_API_KEY` it posts cases to `https://api.typesafe.ai/v1/systemone` (`jev-latest`), otherwise to OpenRouter's System One endpoint (`typesafe/jev-1.13`), caches the answers and prints the cost of each run. Integration evidence: [`layaft/teachers.py`](https://github.com/zamax14/Laya-Finetune/blob/6d144832e3ab2ceed7505829f5d009de753bf57e/layaft/teachers.py).

## Get started

Install, write a task YAML, then generate, verify, train and validate.

```sh
pip install laya-finetune
layaft generate task=invoices backend=ollama n=216 context=all
layaft verify task=invoices llm=gemma4:31b
layaft train task=invoices profile=full ctx=16k   # Jev teacher used when TYPESAFE_API_KEY is set
layaft val task=invoices model=runs/invoices-16k ctx=16k
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results and task examples: [github.com/zamax14/Laya-Finetune#results](https://github.com/zamax14/Laya-Finetune#results)
- PyPI package: [pypi.org/project/laya-finetune/](https://pypi.org/project/laya-finetune/)

## Limits and data handling

Generated cases (synthetic text) go to the LLM backends you choose and, with the teacher on, to TypeSafe or OpenRouter. Results in the README are the maintainer's own small hand-written test sets.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 6d144832e3ab](https://github.com/zamax14/Laya-Finetune/tree/6d144832e3ab2ceed7505829f5d009de753bf57e). Inspected the README, LICENSE and `layaft/teachers.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
