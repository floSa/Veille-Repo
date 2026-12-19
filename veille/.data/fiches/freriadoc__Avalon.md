---
schema: 1
depot: freriadoc/Avalon
source_readme_sha: f4335144eb0207fa
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [GPU, beaucoup de RAM]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# freriadoc/Avalon

> Fork de llama.cpp pour faire tourner de gros modèles MoE sur un seul GPU grand public avec experts en RAM.

## Le problème
Un modèle de 89 Go ne tient pas dans la VRAM d'un GPU grand public ; llama.cpp ralentit ou plante quand la RAM manque.

## Ce que ça fait vraiment
Place les poids denses et un cache d'experts sur le GPU, calcule les experts manquants sur le CPU, avec un cache RAM d'experts géré par Avalon (lecture O_DIRECT). Décodage spéculatif MTP, attention parcimonieuse pour long contexte. Revendique 98 t/s sur RX 7900 XT avec Qwen3.8-Flash-Next et un test comparatif contre Strata. Mesures publiées, non vérifiées par un tiers sauf une section « rapporté par des utilisateurs ».

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    D["Disque NVMe"] --> R["Cache RAM d'experts"]
    R --> G["Cache d'experts GPU"]
    R --> C["Experts sur CPU"]
    G --> S["llama-server"]
    C --> S
    S --> A["API compatible OpenAI"]
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/freriadoc/Avalon/main/install.sh | bash
avalon-server
hf download freriadoc/Qwen3.8-Flash-Next-Avalon-GGUF --local-dir Qwen3.8-Flash-Next-Avalon-GGUF
```

## Coût et pièges
Environ 98 Go de disque, 16 Go de RAM minimum, GPU AMD RDNA3 de référence, sudo pour certains réglages noyau. L'installateur ne gère que ROCm. Le README fourni est tronqué : la suite (options, deux GPU) n'est pas lue.

## Ce que ce n'est pas
Pas un nouveau modèle : un moteur d'inférence. Les chiffres viennent d'une seule machine du mainteneur. Code des noyaux écrit par IA, de l'aveu de l'auteur.

## Alternatives
Strata (comparé dans le README) : plus rapide en préremplissage sur CUDA ; llama.cpp en amont.

## Pour toi
À surveiller : très utile si tu inféres de gros MoE sur GPU AMD grand public ; fragile, un seul mainteneur.

