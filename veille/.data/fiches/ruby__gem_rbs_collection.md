---
schema: 1
depot: ruby/gem_rbs_collection
source_readme_sha: 8e67e0c40ecb96aa
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ruby/gem_rbs_collection

> **Collection communautaire de signatures de types RBS pour les gems Ruby sans types.**

## Le problème
Beaucoup de gems ne livrent pas de signatures, ce qui laisse le vérificateur de types aveugle.

## Ce que ça fait vraiment
Range les fichiers RBS dans un dossier par gem sous `gems/`. La commande `rbs collection` les résout et les installe, puis `rbs` et `steep` les chargent sans configuration. Des scripts aident à créer et vérifier les entrées.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["bin/init_new_gem"] --> GEMS["gems/"]
  CHK["check-untyped-call.rb"] --> GEMS
  GEMS --> STR["gems/stripe/"]
  GEMS --> AR["gems/activerecord/"]
  DOC["docs/CONTRIBUTING.md"] --> INIT
```

## Essayer
```bash
rbs collection init
rbs collection install
```

## Coût et pièges
Gratuit, pour un projet Ruby avec RBS. La qualité peut varier d'une gem à l'autre.

## Ce que ce n'est pas
Ce n'est pas un vérificateur de types, seulement des définitions. Ce n'est pas maintenu par les auteurs de chaque gem.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car cela ne concerne que le typage de code Ruby, absent d'une pile data en Python.

