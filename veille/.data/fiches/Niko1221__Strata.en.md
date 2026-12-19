# Niko1221/Strata

> Local application that downloads and serves quantized language models on your GPU, with no account.

## The problem
Running a large model at home means picking a quantization suited to your video memory and wiring up your tools.

## What it actually does
A desktop app (Windows, Linux, macOS) and a terminal command (`strata launch`) offer model bundles sized by GPU memory: 12, 24 or 32 GB of VRAM, or high RAM for the Hy4-Flash variants. The engine suited to the GPU is downloaded on first launch. OpenAI-compatible and Anthropic-compatible APIs serve Claude Code, Codex CLI, OpenCode and others via `strata connect`.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  APP["Appli bureau ou strata launch"] --> ENG["Moteur selon le GPU"]
  HF["Paquets Hugging Face"] --> ENG
  ENG --> API["API compatible OpenAI et Anthropic"]
  API --> TOOLS["Claude Code, Codex CLI, OpenCode"]
```

## Trying it
```bash
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
strata launch
strata connect
```

## Cost and gotchas
Free software, but your machine matters: 6 GB of VRAM or a 16 GB Mac to get started, 12 to 32 GB for the large bundles. Several GB of models to download. The install script is pulled from a release: read it before running it.

## What it is not
Not a model provider: the weights come from other organizations. Performance is not detailed in the README, which points to a benchmarks page.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: interesting for testing local models with your coding tools, but a young project (2026) with a single apparent author and many open issues.
