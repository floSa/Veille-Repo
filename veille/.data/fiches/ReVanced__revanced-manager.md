---
schema: 1
depot: ReVanced/revanced-manager
source_readme_sha: bce8ade1dda5f7b7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ReVanced/revanced-manager

> **Application** Android qui applique des correctifs ReVanced à des applications installables.

## Le problème
Modifier le comportement d'une application Android demande des compétences en rétro-ingénierie.

## Ce que ça fait vraiment
Télécharge des applications, sélectionne et applique des correctifs via ReVanced Patcher.
Gère correctifs, signature, thèmes et mises à jour.
Se présente comme la suite de Vanced.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.dart"] --> V["Views"]
  V --> VM["ViewModels"]
  VM --> S["Services"]
  S --> P["ReVanced Patcher"]
  S --> G["API GitHub"]
  M --> A["MainActivity.kt"]
```

## Essayer
Aucune commande documentée : téléchargement sur revanced.app/download ou Releases, puis suivre la documentation.

## Coût et pièges
Gratuit, GPL-3.0. Modifier une application peut violer ses conditions d'usage.

## Ce que ce n'est pas
Pas un magasin d'applications ni un outil de développement.
Les applications patchées sont re-signées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Aucun lien avec la data et un risque contractuel sur les applications modifiées : à laisser de côté.

