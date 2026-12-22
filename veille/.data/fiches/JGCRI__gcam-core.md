---
schema: 1
depot: JGCRI/gcam-core
source_readme_sha: 7848e9607f4e4691
ecrite_le: 2026-12-22
nature: modèle
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# JGCRI/gcam-core

> **Modèle intégré** énergie, eau, sols, économie et climat pour chercheurs en prospective.

## Le problème
Étudier l'effet d'une politique climatique oblige à relier énergie, agriculture, eau et économie. Des modèles séparés ignorent leurs rétroactions.

## Ce que ça fait vraiment
Modèle dynamique récursif porté par le JGCRI du laboratoire PNNL. Il exécute un scénario configuré, résout les marchés entre secteurs et projette offre, demande, usage des sols, émissions et effets climatiques, de 1990 à 2100.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.cpp"] --> scen["scenario.cpp"]
  scen --> world["world.cpp"]
  sect["sector.cpp"] --> market["marketplace.cpp"]
  solver["solver_factory.cpp"] --> market
  sect --> land["land_allocator.cpp"]
  sect --> climate["hector_model.cpp"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide « Getting Started with GCAM ».

## Coût et pièges
Modèle en C++ à compiler et configurer. La prise en main demande des connaissances en économie de l'énergie.

## Ce que ce n'est pas
Ce n'est pas un modèle climatique physique détaillé ni une prévision : les résultats dépendent des hypothèses de scénario.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf mission climat ou énergie : c'est de la modélisation économique, pas de l'apprentissage automatique.

