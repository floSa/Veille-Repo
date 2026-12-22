---
schema: 1
depot: CLIUtils/CLI11
source_readme_sha: 9345eaa51996b19d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# CLIUtils/CLI11

> **Analyseur de ligne de commande C++11**, en en-têtes seuls, pour les développeurs C++.

## Le problème
Lire et valider des arguments à la main en C++ est long et fragile.

## Ce que ça fait vraiment
Options, drapeaux, sous-commandes, validateurs, aide et fichiers TOML ou INI.
Utilisable en un fichier unique ou précompilé pour raccourcir la compilation.
Aucune dépendance au-delà de C++11.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["CLI/CLI.hpp"] --> APP["App.hpp"]
  APP --> OPT["Option.hpp"]
  OPT --> VAL["Validators.hpp"]
  APP --> FMT["Formatter.hpp"]
  APP --> CFG["Config.hpp"]
  PRE["Precompile.cpp"] --> INL["impl/App_inl.hpp"]
```

## Essayer
```bash
cmake -S . -B build -DCLI11_PRECOMPILED=ON
```
Ou copier `CLI11.hpp` de la dernière version dans le dossier d'inclusion.

## Coût et pièges
Gratuit. En mode en-têtes seuls, chaque unité de compilation recompile toute la bibliothèque.

## Ce que ce n'est pas
Pas une bibliothèque d'interface en terminal : elle analyse les arguments.

## Alternatives
Aucun dépôt cité comme meilleur ; le README compare Boost Program Options, TCLAP et argparse.

## Pour toi
Utile seulement si tu écris un outil en C++ ; en Python, hors sujet.

