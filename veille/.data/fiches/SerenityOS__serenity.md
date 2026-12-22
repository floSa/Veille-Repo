---
schema: 1
depot: SerenityOS/serenity
source_readme_sha: 6e34eb0b5773a254
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# SerenityOS/serenity

> **Système** d'exploitation graphique de type Unix, écrit de zéro, à l'esthétique des années 90.

## Le problème
Les systèmes modernes sont trop gros pour être compris de bout en bout.
Ici noyau, bibliothèques, interface et navigateur vivent dans un seul dépôt.

## Ce que ça fait vraiment
Un noyau 64 bits préemptif pour x86, Arm et RISC-V, avec système de fichiers ext2 et pile réseau.
Des services système, un navigateur avec JavaScript et WebAssembly, des applications et des jeux.
Aucune dépendance extérieure pour le système lui-même ; plus de trois cents portages de logiciels libres.
La compilation croisée lance une instance QEMU.

## Comment c'est branché
```mermaid
flowchart TD
  U["Applications GUI"] --> C["LibC"]
  U --> S["Services système"]
  B["Browser"] --> W["LibWeb"]
  C --> K["Kernel API"]
  K --> N["Noyau"]
  N --> D["Pilotes"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie aux instructions de compilation de SerenityOS et de Ladybird.

## Coût et pièges
Gratuit. Compilation lourde depuis Linux, macOS ou Windows avec WSL2, exécutée dans QEMU.
Langage C++ (hors liste des prérequis) et chaîne de compilation croisée à prévoir.

## Ce que ce n'est pas
Pas un système pour le travail quotidien ni un dérivé de Linux.
Le README le présente comme un système fait par ses auteurs, pour eux.

## Alternatives
- Ladybird : le navigateur issu du projet, qui tourne aussi sur les hôtes de compilation.

## Pour toi
Bon terrain d'étude des systèmes, mais sans effet sur un travail data ou IA : à garder pour la curiosité.

