---
schema: 1
depot: Jetsku/KytyPS5
source_readme_sha: 07bcc58ba00a8764
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Jetsku/KytyPS5

> **Fork expérimental** d'une couche de traduction PlayStation 5 pour Windows et Linux.

## Le problème
Les jeux PS5 ne tournent pas sur PC.
La compatibilité exige de traduire appels système et graphismes.

## Ce que ça fait vraiment
En C++, il charge un jeu, reprend ses bibliothèques système et rend en Vulkan 1.3.
La branche intègre le moteur de rendu U59 et des correctifs pour Demon's Souls.
Un lanceur et un outil de mise à jour sont fournis ; macOS est expérimental.

## Comment c'est branché
```mermaid
flowchart TD
  LA["src/launcher"] --> LD["src/loader"]
  LD --> LI["src/libs"]
  LI --> GF["src/graphics"]
  GF --> CM["src/common"]
  TP["3rdparty"] --> GF
  T["tests"] --> LI
```

## Essayer
```bash
git submodule update --init --recursive
cmake --build _Build/linux --target launcher --parallel
./_Build/linux/install/kyty_emulator --game "/games/ExampleGame"
```
La configuration CMake complète précède le build dans le README.

## Coût et pièges
GPU Vulkan 1.3 et processeur x86-64. Seuls des jeux obtenus légalement sont à utiliser.
Plantages et défauts graphiques attendus.

## Ce que ce n'est pas
Ce n'est pas affilié à Sony, et aucun 60 FPS n'est revendiqué.
Les badges et la description générale visent le projet amont.

## Alternatives
- Cosmo/KytyPS5 : fork pour Xbox Series X.

## Pour toi
À ignorer : émulation de jeux, sans lien avec ton travail.

