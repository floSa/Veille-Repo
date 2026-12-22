---
schema: 1
depot: skypjack/entt
source_readme_sha: 31bb6dd3386fd9a0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# skypjack/entt

> **Bibliothèque C++ d'en-têtes, système entité-composant et utilitaires pour le jeu.**

## Le problème
Gérer de nombreux objets à comportements variés avec l'héritage devient rigide et lent.

## Ce que ça fait vraiment
Un registre crée des entités, leur attache des composants et les interroge par vues. S'ajoutent réflexion à l'exécution, graphe d'exécution, signaux, gestion de ressources et conteneurs.

## Comment c'est branché
```mermaid
flowchart TD
  APP["Application C++"] --> REG["registry.hpp"]
  APP --> VIEW["view.hpp"]
  REG --> STO["storage.hpp"]
  STO --> SP["sparse_set.hpp"]
  APP --> META["meta.hpp"]
  APP --> FLOW["flow.hpp"]
```

## Essayer
```bash
brew install skypjack/entt/entt
```

## Coût et pièges
Gratuit. Exige un compilateur C++20 ; les tests demandent CMake 3.28 et GoogleTest.

## Ce que ce n'est pas
Pas un moteur de jeu : ni rendu ni physique. Les performances annoncées sont à mesurer avec l'option de banc d'essai.

## Alternatives
Aucune nommée avec un dépôt dans le README.

## Pour toi
Pertinent pour une simulation C++ à nombreux agents ; sans objet pour un travail ML en Python.

