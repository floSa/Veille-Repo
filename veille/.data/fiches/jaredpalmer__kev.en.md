# jaredpalmer/kev

> Small decision models (yes/no, choice, score) to train and serve yourself, compatible with the Jev API.

## The problem
Classifying text (ticket routing, urgency) with a hosted LLM costs money on every call and does not give calibrated probabilities.

## What it actually does
Four sizes (0.8B, 4B, 9B, 27B) built on Qwen. A request asks several independent questions about the same text and returns calibrated probabilities. The local server imitates the TypeSafe System One API. Fine-tuning on your own examples is documented, along with a deployment on Modal.

## How it is wired
```mermaid
flowchart TD
  A["Client (SDK TypeSafe ou curl)"] --> B["kev.serve /v1/systemone"]
  B --> C["Base Qwen + adaptateur LoRA"]
  C --> D["Tête pointeur"]
  D --> E["Probabilités calibrées"]
  F["kev.train"] --> C
```

## Trying it
```bash
git clone https://github.com/jaredpalmer/kev.git && cd kev
uv sync --extra serve
uv run --extra serve python -m kev.serve --run jaredpalmer/kev-4b --port 8009
```

## Cost and gotchas
Python 3.12 or 3.13 and uv; GPU recommended (CUDA or Apple Silicon). Do not run `pip install kev`: it is a different package. The Modal deployment is billed (about $1 for a 4B training run on H100, according to the README).

## What it is not
Not a chat LLM. The 27B only fits on an 80 GB card. Beyond 8,192 tokens, the small models lose accuracy.

## Alternatives
Jev (hosted by TypeSafe): a bit more accurate, but paid and closed.

## For you
Watch: very relevant for local calibrated classification, but very recent (created in September 2026) and run by a single person.
