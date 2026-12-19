---
schema: 1
depot: leejet/sdcpp-webui
source_readme_sha: 6a619d7d5163dd0c
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# leejet/sdcpp-webui

> Interface web Vue légère pour piloter un serveur stable-diffusion.cpp, génération d'images et de vidéos.

## Le problème
Le serveur `stable-diffusion.cpp` expose une API native sans interface pratique pour régler prompts, LoRA, tailles et entrées de référence.

## Ce que ça fait vraiment
L'interface appelle l'API `sdcpp` (capabilities, img_gen, vid_gen, jobs) et choisit image ou vidéo selon la recette. Elle gère prompt négatif, échantillonneur, LoRA, images d'init, masques, contrôles et aperçu des jobs avec annulation. Un « Enhance » optionnel passe par une API compatible OpenAI. Elle se compile en un seul `index.html`, intégrable à `sd-server`.

## Comment c'est branché
```mermaid
flowchart LR
  A[App.vue] --> B[src/lib API et mapping]
  B --> C[/sdcpp/v1/img_gen et vid_gen/]
  C --> D[Serveur stable-diffusion.cpp]
  B --> E[Jobs: polling et annulation]
  A --> F[API compatible OpenAI: Enhance]
```

## Essayer
```bash
pnpm install
pnpm dev
pnpm build
pnpm build:header
pnpm type-check
```

## Coût et pièges
Gratuit. Il faut Node 20+, pnpm 10+ et un serveur `stable-diffusion.cpp` avec l'API `sdcpp` activée, donc un GPU en pratique pour générer (non précisé). Les réglages, clé d'API comprise, sont stockés dans le localStorage du navigateur ; CORS à gérer.

## Ce que ce n'est pas
Ce n'est pas un moteur de génération : sans serveur backend, il ne fait rien. Il n'utilise pas les routes compatibles OpenAI ou A1111 pour générer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Adopter si tu fais tourner `stable-diffusion.cpp` en local : interface fine, alignée sur l'API native, qui évite d'écrire des appels à la main.

