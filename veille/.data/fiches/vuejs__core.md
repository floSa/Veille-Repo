---
schema: 1
depot: vuejs/core
source_readme_sha: ee86575a4126eb9e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# vuejs/core

> **Le cœur du framework JavaScript Vue, pour des interfaces réactives à base de composants.**

## Le problème
Synchroniser à la main l'interface et les données produit du code fragile.
Sans composants, une interface qui grandit devient illisible.

## Ce que ça fait vraiment
Le dépôt compile gabarits et composants monofichiers en fonctions de rendu.
Le système réactif suit les dépendances et le moteur de DOM virtuel met à jour l'affichage.
Des paquets couvrent le DOM, le rendu serveur et la compilation SSR.

## Comment c'est branché
```mermaid
flowchart TD
  SFC["compileScript.ts"] --> P["parser.ts"]
  P --> CG["codegen.ts"]
  CG --> REN["renderer.ts"]
  RX["reactive.ts"] --> DEP["dep.ts"]
  COMP["component.ts"] --> RX
  DOM["runtime-dom"] --> REN
```

## Essayer
Aucune commande documentée dans le README : la documentation est sur vuejs.org.

## Coût et pièges
Gratuit. Les tickets du dépôt sont réservés aux bogues et aux demandes de fonctionnalités ; les questions vont sur le forum.

## Ce que ce n'est pas
Pas un framework d'application complet : routage et état global viennent d'autres projets.
Ce dépôt contient le cœur, pas une bibliothèque de composants visuels.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : un choix raisonnable pour l'interface d'un outil data interne si l'équipe connaît JavaScript, hors sujet pour la modélisation.

