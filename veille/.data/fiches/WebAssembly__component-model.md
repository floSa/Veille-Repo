---
schema: 1
depot: WebAssembly/component-model
source_readme_sha: e4f10e26b987c4b6
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# WebAssembly/component-model

> **Spécification** du Component Model WebAssembly, pour les auteurs d'outils et de runtimes.

## Le problème
Des modules WebAssembly écrits dans différents langages n'échangent pas facilement des types riches.

## Ce que ça fait vraiment
Le dépôt réunit objectifs, WIT, formats texte et binaire, ABI canonique, liaison et concurrence.
`definitions.py` sert de référence exécutable, avec une suite de tests WAST.
La version 0.2.0 introduit le modèle, la 0.3.0 la concurrence native, la 0.3.1 le type `map`.

## Comment c'est branché
```mermaid
flowchart TD
  goals["design/high-level"] --> exp["Explainer.md"]
  exp --> wit["WIT.md"]
  exp --> abi["CanonicalABI.md"]
  abi --> conc["Concurrency.md"]
  abi --> ref["definitions.py"]
  abi --> tests["test/"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Standard livré par étapes avec WASI ; spécification formelle et interpréteur de référence à venir.

## Ce que ce n'est pas
Ce n'est ni un runtime ni un compilateur.
Pour apprendre à s'en servir, voir la documentation utilisateur séparée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À suivre de loin : il peut compter pour exécuter des plugins isolés en IA, mais tu n'as rien à installer aujourd'hui.

