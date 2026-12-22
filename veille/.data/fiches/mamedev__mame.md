---
schema: 1
depot: mamedev/mame
source_readme_sha: 3fa79762fb4a2058
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# mamedev/mame

> **Émulateur multi-machines de préservation**, pour faire revivre bornes d'arcade, ordinateurs et consoles anciennes.

## Le problème
Le matériel ancien disparaît et ses logiciels avec lui, faute de documentation exécutable sur son fonctionnement.

## Ce que ça fait vraiment
Chaque pilote décrit le matériel d'un système : processeurs, périphériques, vidéo, audio.
Le code sert de documentation, et pouvoir lancer le logiciel valide son exactitude.
Un moteur Lua expose la machine et le rendu aux scripts. MAME a absorbé le projet MESS.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> LUA["luaengine.cpp"]
  LUA --> PIPE["pipeline.cpp pilote"]
  PIPE --> CPU["CPU emules"]
  PIPE --> VID["Sortie video"]
  PIPE --> AUD["Sortie audio"]
  ATA["atastorage.cpp"] --> HD["Image disque"]
```

## Essayer
```bash
make
make SUBTARGET=tiny
```

## Coût et pièges
Compilation C++ longue pour un build complet ; `SUBTARGET=tiny` limite les systèmes.
macOS demande Xcode et SDL 2.0, Windows un environnement MinGW-w64.

## Ce que ce n'est pas
Le README ne fournit ni jeux ni ROM.
Ce n'est pas un projet de performance : l'exactitude prime.
Les contributions se font sous BSD-3-Clause, LGPL-2.1 ou GPL-2.0, à vérifier avant réutilisation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet de rétro-émulation, sans apport pour la data ou l'IA hors curiosité d'architecture C++.

