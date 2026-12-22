---
schema: 1
depot: Crystaelix/Create-Simurail
source_readme_sha: 441656992e39e2d9
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# Crystaelix/Create-Simurail

> **Mod de trains** pour Minecraft, basé sur Create et Sable.

## Le problème
Non documenté : le README ne contient que le nom du projet.

## Ce que ça fait vraiment
D'après le code, un mod de trains compilé par Gradle depuis `src/main`.
JitPack publie l'artefact et un script Python produit le journal des changements.

## Comment c'est branché
```mermaid
flowchart TD
  A["settings.gradle"] --> B["build.gradle"]
  C["gradle.properties"] --> B
  B --> D["src/main/"]
  D --> E["resources"]
  B --> F["jitpack.yml"]
  G["generate_changelog.py"] --> H["changelog.md"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Java requis, ainsi que les mods Create et Sable.

## Ce que ce n'est pas
Ce n'est pas un projet documenté : les fonctions de jeu ne sont pas décrites.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un mod de jeu sans documentation.

