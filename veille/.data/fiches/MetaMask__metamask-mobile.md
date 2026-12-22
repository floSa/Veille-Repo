---
schema: 1
depot: MetaMask/metamask-mobile
source_readme_sha: e6c65a66fe6953b3
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, service tiers, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# MetaMask/metamask-mobile

> **Portefeuille Ethereum mobile** en React Native, donnant accès aux sites utilisant la blockchain.

## Le problème
Utiliser des applications Ethereum depuis un téléphone exige de gérer clés et connexions au réseau.

## Ce que ça fait vraiment
Interface dans `app/components`, adossée à un design system.
Logique et état dans `app/core` et `app/store`, coques natives `android` et `ios`.
Un pont injecté relie les dApps au portefeuille.
Le dépôt inclut tests E2E, traductions, Storybook et synchronisation de skills pour agents IA.

## Comment c'est branché
```mermaid
flowchart TD
  comp["app/components"] --> lib["app/component-library"]
  comp --> core["app/core"]
  core --> store["app/store"]
  core --> andr["android/app"]
  core --> ios["ios/MetaMask"]
  comp --> inpage["scripts/inpage-bridge"]
  tests["tests/"] --> comp
```

## Essayer
```bash
git clone git@github.com:MetaMask/metamask-mobile.git && \
cd metamask-mobile
yarn setup:expo
yarn watch
```

## Coût et pièges
Identifiant de projet Infura requis, ainsi qu'un projet Firebase personnel pour les contributeurs externes.
Node, yarn v4 et watchman ; le build natif demande aussi des versions précises de Ruby.

## Ce que ce n'est pas
Pas un SDK pour construire ses dApps : la documentation développeur est ailleurs.
La licence n'est pas reconnue par GitHub : la lire avant tout réemploi.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour un profil data / IA / MLOps ; seul l'usage de skills partagés entre agents de code mérite un coup d'œil.

