---
schema: 1
depot: AbrahamPaulJ/nightmare-mobile
source_readme_sha: a80dd528c0703ad2
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# AbrahamPaulJ/nightmare-mobile

> Génération d'images, vidéo et musique par IA sur téléphone Android, sur le NPU Snapdragon, sans cloud.

## Le problème
Générer des images ou vidéos avec Stable Diffusion ou FLUX exige un PC avec GPU ou un service cloud.

## Ce que ça fait vraiment
Application Android avec graphe de nœuds tactile façon ComfyUI. Exécute FLUX.2, Z-Image, Qwen Image, SDXL, Wan 2.2 en vidéo et ACE-Step en musique sur le NPU Hexagon, hors ligne. Inpainting, ControlNet, LoRA, import de checkpoints CivitAI. API locale compatible AUTOMATIC1111, désactivée par défaut.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    G["Graphe de nœuds"] --> B["backend/ serveur C++"]
    B --> N["NPU Hexagon QNN"]
    B --> S["stable-diffusion.cpp"]
    M["Modèles téléchargés"] --> B
    B --> R["Image vidéo musique"]
```

## Essayer
```bash
bash backend/build.sh
```
Installation simple : télécharger l'APK depuis les releases ; aucune commande shell n'y est documentée.

## Coût et pièges
Snapdragon avec NPU Hexagon et Android 12 requis ; 12 Go de RAM pour les gros modèles ; plusieurs Go par modèle à télécharger. Licence présente mais non identifiée. Hors Snapdragon : mode dégradé sur CPU ou GPU.

## Ce que ce n'est pas
Pas un outil portable sur tout Android. Les temps annoncés viennent d'un Galaxy S25 Ultra. Pas un serveur d'inférence pour PC.

## Alternatives
local-dream (xororz), dont il est dérivé, est cité pour Stable Diffusion sur NPU.

## Pour toi
À surveiller : référence concrète d'IA générative sur NPU mobile, utile pour l'edge, mais limitée aux Snapdragon.

