---
schema: 1
depot: gkd-kit/gkd
source_readme_sha: 69a52fe7ab4fc39a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# gkd-kit/gkd

> **Application Android** qui clique automatiquement à l'écran selon des règles de sélection personnalisées.

## Le problème
Certaines applications imposent des écrans de démarrage ou des confirmations répétitives. Les faire à la main lasse, et un auto-clic par coordonnées se casse vite.

## Ce que ça fait vraiment
Il repère des nœuds de l'interface avec un sélecteur proche du CSS, puis clique ou agit quand les conditions sont remplies.
Les règles sont locales ou proviennent d'abonnements distants ; aucune n'est fournie par défaut.
Une revue de captures d'écran aide à écrire les règles.

## Comment c'est branché
```mermaid
flowchart TD
  SEL["gkd-selector"] --> APP["gkd-app"]
  DB["gkd-db"] --> APP
  HID["gkd-hidden-api"] --> AND["gkd-android"]
  AIDL["gkd-aidl"] --> AND
  APP --> AND
  FIX["gkd-a11y-fixture"] --> AND
```

## Essayer
Aucune commande documentée dans le README : l'application s'installe depuis les publications du projet.

## Coût et pièges
Gratuit. Il faut ajouter soi-même des règles ou un abonnement tiers, dont il faut vérifier le contenu avant de lui confier son écran.

## Ce que ce n'est pas
Pas un catalogue de règles prêtes à l'emploi. Le projet se dit réservé à l'apprentissage et interdit l'usage commercial ou illégal. Le README est en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : c'est un utilitaire Android personnel, sans lien avec la donnée ou le MLOps.

