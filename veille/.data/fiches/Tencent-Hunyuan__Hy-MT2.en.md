# Tencent-Hunyuan/Hy-MT2

> **Family of translation models** in 33 languages that follows instructions, for AI engineers.

## The problem
A generic translator poorly respects glossaries, style, tags or JSON structure.
Large models are expensive for bulk translation.

## What it actually does
Three sizes: 1.8B, 7B and 30B-A3B, with FP8 and GGUF variants, including a 1.25-bit one of about 440 MB.
Prompt templates cover terminology, style, delimiters and structured data.
The repository provides fine-tuning (DeepSpeed, LLaMA-Factory) and the IFMTBench benchmark with rules and an LLM judge.

## How it is wired
```mermaid
flowchart TD
  U["utilisateur"] --> M["modèles Hy-MT2"]
  D["jeux de test"] --> E["run_eval.py"]
  E --> S["scoring.py"]
  S --> V["rule_validators.py"]
  S --> J["llm_judge.py"]
  T["train.py DeepSpeed"] --> M
```

## Trying it
```bash
uv venv --python 3.12 --seed --managed-python
source .venv/bin/activate
git clone https://github.com/vllm-project/vllm.git
cd vllm
uv pip install --editable . --torch-backend=auto
vllm serve tencent/Hy-MT2-30B-A3B --tensor-parallel-size 1
```

## Cost and gotchas
Read the license before any commercial use. The 30B needs a serious GPU and `transformers>=5.6.0`.
The 1.25-bit GGUF depends on an STQ kernel shipped in a llama.cpp PR.

## What it is not
The quality comparisons come from the authors: redo them on your languages and your domain.
These are not general-purpose conversation models, and they have no default system prompt.

## Alternatives
Not documented: the README compares with other models without naming a repository.

## For you
Worth watching and testing on your own corpus, because instruction-following translation in a small model is useful, but the license and scores need checking.
