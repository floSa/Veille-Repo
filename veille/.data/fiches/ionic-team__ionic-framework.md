---
schema: 1
depot: ionic-team/ionic-framework
source_readme_sha: 7f870261157f65cb
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# ionic-team/ionic-framework

> **Des composants web pour créer des applications mobiles et PWA depuis une seule base.**

## Le problème
Maintenir une application mobile et une version web double le travail d'interface.

## Ce que ça fait vraiment
Le cœur est écrit en Web Components dans `core`.
Des paquets Angular, React et Vue enveloppent ces composants.
Des guides de migration accompagnent les versions majeures, et des applications de démonstration servent de point de départ.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["core/src"] --> ANG["packages/angular"]
  CORE --> REACT["packages/react"]
  CORE --> VUE["packages/vue"]
  REACT --> RR["packages/react-router"]
  REL["scripts/release.sh"] --> ANG
  DOC["docs"] --> CORE
```

## Essayer
Aucune commande documentée dans le README : il renvoie vers la documentation de démarrage.

## Coût et pièges
Gratuit. Les migrations entre versions majeures (de v3 à v8) sont à prévoir.

## Ce que ce n'est pas
Ce n'est pas un moteur natif : l'interface repose sur les technologies web.
Les versions Ionic 1 à 3 vivent dans d'autres dépôts.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : développement d'applications mobiles, hors du cœur data et MLOps.

