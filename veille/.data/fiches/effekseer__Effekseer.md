---
schema: 1
depot: effekseer/Effekseer
source_readme_sha: c52ae620f8de63ad
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# effekseer/Effekseer

> **Éditeur d'effets de particules** pour le jeu, avec des moteurs d'exécution à intégrer.

## Le problème
Créer des effets visuels à la main oblige les programmeurs à faire le travail des graphistes.

## Ce que ça fait vraiment
Un éditeur permet de concevoir les effets, que des runtimes rejouent dans l'application.
Vise DirectX, Metal, Vulkan, OpenGL et WebGL.
Des greffons existent pour Unity, Godot, Unreal et Cocos2d-x.

## Comment c'est branché
```mermaid
flowchart TD
  L["EffekseerLauncher"] --> ED["Dev/Editor"]
  FBX["fbxToEffekseerModelConverter"] --> ED
  ED -->|"effets exportés"| CPP["Dev/Cpp runtimes"]
  CM["Dev/CMakeLists.txt"] --> CPP
  EX["Examples/"] --> CPP
```

## Essayer
Aucune commande documentée. La compilation est décrite dans le document HowToBuild.

## Coût et pièges
Gratuit sous MIT. La branche `master` est en développement : ne pas l'utiliser en production.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu ni un outil de visualisation de données.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car les effets de particules de jeu n'ont pas de place dans un travail data ou IA.

