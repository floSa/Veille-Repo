---
schema: 1
depot: weicj/vLLM-2080Ti-Definitive
source_readme_sha: 2f47f8130f63ba8e
ecrite_le: 2026-12-19
nature: outil
deploiement: docker
prerequis: [GPU, Docker]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# weicj/vLLM-2080Ti-Definitive

> Fork de vLLM avec correctifs pour servir de gros modèles sur des GPU Turing (SM75) comme les 2080 Ti.

## Le problème
Les GPU Turing anciens (2080 Ti, T10, T4, TITAN RTX) ne sont plus la cible de vLLM, ce qui bloque l'inférence de modèles récents sur ce matériel.

## Ce que ça fait vraiment
Image Docker basée sur un nightly de vLLM, avec correctifs SM75, extension FlashQLA, profils de lancement par matériel et lanceur interactif. Profils pour Qwen4-35B-A3B, Qwen3.8-27B, Inkling 2 Mini et d'autres, en 2, 4 ou 8 GPU. Débits de préremplissage et de décodage publiés par profil.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[launcher.sh] --> B[profiles/ matériel + modèle]
  B --> C[Image Docker vLLM nightly]
  C --> D[Correctifs SM75 + FlashQLA]
  D --> E[GPU Turing TP/PP]
```

## Essayer
```bash
git clone https://github.com/weicj/vLLM-2080Ti-Definitive.git
cd vLLM-2080Ti-Definitive
export VLLM_DOCKER_IMAGE="ghcr.io/weicj/vllm-2080ti-definitive:v$(cat VERSION)"
docker pull "$VLLM_DOCKER_IMAGE"
./launcher.sh
```

## Coût et pièges
Docker, NVIDIA Container Toolkit et pilote compatible CUDA 13.2. Matériel dédié : deux à huit cartes. Le décodage mesuré suppose une acceptation spéculative élevée sur continuation synthétique ; les gains réels varient.

## Ce que ce n'est pas
Pas un vLLM générique : utile seulement sur Turing. Les chiffres sont des mesures de l'auteur, certains profils sont expérimentaux. Cartes de 11 Go et 22 Go non mélangeables pour les routes documentées.

## Alternatives
Aucune alternative nommée dans le README, hors vLLM amont dont c'est un fork.

## Pour toi
À ignorer sauf si tu possèdes des GPU Turing : le fork est précis et documenté, mais il ne sert qu'à ce matériel.

