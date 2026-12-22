---
schema: 1
depot: DFHack/df-structures
source_readme_sha: 8b34aefb7fc5d108
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# DFHack/df-structures

> **Description XML** des structures mémoire de Dwarf Fortress, sur laquelle repose DFHack.

## Le problème
Maintenir à la main des listes d'adresses et de décalages devient vite ingérable à chaque version du jeu.

## Ce que ça fait vraiment
Liste les champs dans l'ordre, comme une définition de structure C++.
Valide les fichiers avec un schéma et génère les en-têtes C++ par `codegen.pl`.
Conserve à part les adresses des objets globaux.

## Comment c'est branché
```mermaid
flowchart TD
  UN["df.unit.xml"] --> CG["codegen.pl"]
  WO["df.world.xml"] --> CG
  XS["data-definition.xsd"] --> CG
  SY["symbols.xml"] --> CG
  CG --> L1["lower-1.xslt"]
  CG --> TD["generate-type-dump.py"]
```

## Essayer
Aucune commande documentée ; voir `SYNTAX.rst` et `new-release-processing.rst`.

## Coût et pièges
Le travail est à refaire à chaque nouvelle version du jeu.
Aucune licence déclarée.

## Ce que ce n'est pas
Pas DFHack lui-même.
Pas un format générique de description mémoire prêt à réutiliser.

## Alternatives
Aucune citée comme alternative ; Dwarf Therapist n'est mentionné que pour son format d'adresses.

## Pour toi
Ignorer : données de rétro-ingénierie d'un jeu, sans usage en data ou MLOps.

