---
schema: 1
depot: abseil/abseil-cpp
source_readme_sha: ef96eba1d2e35b51
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# abseil/abseil-cpp

> **Bibliothèques C++ de Google** qui complètent la bibliothèque standard, pour développeurs C++.

## Le problème
La bibliothèque standard C++ manque d'utilitaires, ou n'offre pas les variantes adaptées à de grosses bases de code.

## Ce que ça fait vraiment
Code C++17 tiré de la base interne de Google : conteneurs « Swiss table », chaînes, temps, synchronisation, hachage, aléatoire.
`absl::Status` et `StatusOr` gèrent les erreurs ; il y a aussi journalisation, options de ligne de commande et outils de débogage.
Le module `base` est le socle dont dépend tout le reste.

## Comment c'est branché
Schéma simplifié en couches, d'après le diagramme fourni.
```mermaid
flowchart TD
  DEV["debugging, log, flags"] --> FUN["strings, time, synchronization"]
  FUN --> CONT["container, types, memory"]
  CONT --> BASE["absl/base"]
  STAT["status"] --> BASE
```

## Essayer
Aucune commande documentée dans le README ; Bazel et CMake sont les systèmes de build officiels, décrits dans le Quickstart.

## Coût et pièges
Gratuit, Apache-2.0. Il faut un compilateur C++17. Google recommande de suivre la branche principale ; des versions LTS existent.

## Ce que ce n'est pas
Pas un remplacement de la bibliothèque standard, le README le précise.
La compatibilité promise a des conditions, à lire avant adoption.

## Alternatives
Aucune alternative nommée dans le README, hormis la bibliothèque standard.

## Pour toi
À ignorer tant que tu n'écris pas de C++, car son intérêt n'apparaît que dans des extensions natives ou des moteurs d'inférence.

