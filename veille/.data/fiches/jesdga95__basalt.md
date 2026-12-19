---
schema: 1
depot: jesdga95/basalt
source_readme_sha: 698844de5f5feb1c
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [GPU, beaucoup de RAM, version de Python]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# jesdga95/basalt

> Moteur d'inférence local de LLM pour GPU NVIDIA Blackwell, avec une API compatible OpenAI et Anthropic.

## Le problème
Faire tourner des gros modèles à experts (MoE) en local demande de répartir les poids entre VRAM et RAM système avec des noyaux adaptés au matériel récent.

## Ce que ça fait vraiment
Sert une douzaine de modèles (Qwen, DeepSeek, Gemma, Mistral, etc.) au format `.basalt` via `basalt serve`, avec les experts qui ne tiennent pas en VRAM placés en RAM. Prend en charge les images, parfois la vidéo, des brouillons de décodage et plusieurs GPU. Expose `/v1/chat/completions`, `/docs` et `/health`.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  C["Client OpenAI / Anthropic"] --> S["basalt serve"]
  CFG["basalt_config.json"] --> S
  P["Pack .basalt (Hugging Face)"] --> S
  S --> G["GPU Blackwell (VRAM)"]
  S --> R["RAM système (experts)"]
```

## Essayer
```bash
cd basalt-vX.Y.Z-linux-x64
uv sync
bin/basalt doctor
uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
bin/basalt serve --config basalt_config.json
```

## Coût et pièges
Exige une carte Blackwell (sm_120 ou GB10), un pilote R580 et CUDA 13, plus beaucoup de RAM pour les experts. Les archives Linux demandent glibc 2.38 (pas Ubuntu 22.04). 557 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un remplaçant général de llama.cpp ou vLLM : il ne tourne que sur du Blackwell. Les noms de modèles sont ceux du README, non vérifiés ici.

## Alternatives
llama.cpp : crédité dans le README, fonctionne sur d'autres matériels, à préférer sans carte Blackwell.

## Pour toi
À surveiller : intéressant si tu possèdes une RTX Blackwell ou un DGX Spark, inutile sinon.

