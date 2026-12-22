---
schema: 1
depot: boykopovar/AnyPS5
source_readme_sha: 01cf47f182ce0b30
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# boykopovar/AnyPS5

> **Un outil qui porte des exécutables PS5 vers Linux et Windows, sans émulation.**

## Le problème
Un exécutable de console ne tourne pas sur un PC : format et bibliothèques système diffèrent.

## Ce que ça fait vraiment
Un relinker convertit l'exécutable au format natif de la cible.
Des implémentations des bibliothèques système PRX sont liées dynamiquement.
Un pilote graphique et un recompilateur de shaders produisent du SPIR-V. Manettes, clavier et souris sont configurables.

## Comment c'est branché
```mermaid
flowchart TD
  P["RelinkerPipeline.cpp"] --> A["CodeInstructionCollector.cpp"]
  P --> G["GamePatch.cpp"]
  P --> N["Exécutable natif"]
  N --> PRX["core/libs/prx"]
  PRX --> D["libSceAgcDriver"]
  R["shader/recompiler"] --> S["SpirvBackend"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie aux guides d'usage et de compilation, et à un convertisseur web.

## Coût et pièges
Gratuit. Les états non pris en charge arrêtent le programme avec une exception.
L'utilisateur doit obtenir ses binaires légalement et respecter leurs licences.

## Ce que ce n'est pas
Ce n'est pas un émulateur, et aucun jeu, firmware ni clé n'est fourni.
La compatibilité varie par titre ; le projet n'est pas affilié à Sony.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : ingénierie de compatibilité de jeux, sans usage data ou MLOps et avec un cadre juridique délicat.

