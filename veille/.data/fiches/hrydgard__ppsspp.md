---
schema: 1
depot: hrydgard/ppsspp
source_readme_sha: e7d8bfee0ba33a3b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# hrydgard/ppsspp

> **Émulateur PSP** multiplateforme pour ordinateurs et mobiles, sans fichier BIOS.

## Le problème
Les jeux PSP ne tournent plus que sur une console ancienne.

## Ce que ça fait vraiment
Émulation de haut niveau du système PSP en C++, avec compilateurs à la volée pour le processeur.
Rendu OpenGL, Vulkan, Direct3D 11 ou logiciel.
Multijoueur ad hoc par serveurs relais, RetroAchievements et débogueur intégré.

## Comment c'est branché
```mermaid
flowchart TD
  UI["UI/"] --> CORE["Core/"]
  CORE --> GPU["GPU/"]
  GPU --> BK["Common/GPU/"]
  UI --> SDL["SDL/"]
  UI --> AND["android/"]
  EXT["ext/"] --> CORE
```

## Essayer
Aucune commande documentée ; les instructions de compilation sont dans le wiki, les builds sur le site officiel.

## Coût et pièges
Gratuit. Les jeux ne sont pas fournis. Annoncé à l'origine sous GPL 2.0 ou plus, licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un émulateur de bas niveau ni une source de jeux.
La compatibilité varie selon les titres.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : loisir, sans application data ou MLOps.

