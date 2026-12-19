---
schema: 1
depot: ardia-browser/ardia
source_readme_sha: e9af7d2b14babf03
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# ardia-browser/ardia

> Navigateur macOS bâti sur Chromium, inspiré de Dia et d'Arc, pour qui veut une barre latérale et uBlock intégré.

## Le problème
Les navigateurs courants imposent leur barre d'outils, leurs services Google et leurs pings de télémétrie. Passer d'Arc ou de Dia à autre chose fait perdre l'ergonomie.

## Ce que ça fait vraiment
Un vrai Chromium (framework de Chrome, patché) piloté par une interface native écrite en Rust sur GPUI. Barre d'adresse dans la barre latérale, deux à trois panneaux par fenêtre, profils séparés, uBlock Origin intégré, services Google retirés. La synchronisation passe par ton iCloud Drive, chiffrée.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[ardia-app] --> B[ardia-ui]
  A --> C[ardia-state]
  A --> D[ardia-engine]
  D --> E[ArdiaCore Chromium patché]
  A --> F[core-rs sync import maj]
```

## Essayer
```bash
brew install ardia-browser/tap/ardia
brew install ardia-browser/tap/ardia@nightly
nix run github:ardia-browser/ardia
```

## Coût et pièges
Gratuit. Version macOS 14+, Apple Silicon surtout ; Windows, Linux, iPhone et Android sont annoncés. Compiler soi-même exige Xcode 26+, Rust, Node 24 et pnpm ; passkeys et cartes enregistrées ne marchent pas sur un build signé par un autre. Plus de 2 000 issues ouvertes.

## Ce que ce n'est pas
Pas un outil data ni un navigateur d'automatisation. Pas d'IA intégrée : le README renvoie à une CLI à brancher soi-même. DRM Netflix et passkeys sont partiels.

## Alternatives
Aucune alternative nommée sous forme de dépôt dans le README (Arc et Dia sont des produits cités comme modèles).

## Pour toi
À ignorer pour ton travail data / IA / MLOps : c'est un navigateur de confort personnel, sans lien avec la chaîne ML.

