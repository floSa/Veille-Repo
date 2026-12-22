---
schema: 1
depot: ungoogled-software/ungoogled-chromium
source_readme_sha: e6fb95647622bc99
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# ungoogled-software/ungoogled-chromium

> **Navigateur Chromium** débarrassé des services Google, pour ceux qui veulent contrôle et vie privée.

## Le problème
Chromium dépend encore de services web et de binaires Google.
L'utilisateur ne contrôle pas ces échanges.

## Ce que ça fait vraiment
Le dépôt ne contient pas Chromium : des scripts téléchargent les sources.
Ils élaguent les binaires, remplacent les domaines Google, puis appliquent les patches dans l'ordre.
Safe Browsing est désactivé, et de nombreux réglages s'activent à la main.

## Comment c'est branché
```mermaid
flowchart TD
  CV["chromium_version.txt"] --> DW["utils/downloads.py"]
  DW --> PB["utils/prune_binaries.py"]
  PB --> DM["utils/domain_substitution.py"]
  DM --> PA["utils/patches.py"]
  SE["patches/series"] --> PA
  VP["devutils/validate_patches.py"] --> SE
```

## Essayer
```bash
brew install --cask ungoogled-chromium
```

## Coût et pièges
Les binaires fournis par des contributeurs ne sont pas garantis authentiques.
Compiler demande les dépôts propres à chaque plateforme (voir docs/building.md).

## Ce que ce n'est pas
Pas un navigateur durci clé en main : sans Safe Browsing, tu perds une protection.
Pas de synchronisation Google ni de garantie de mises à jour automatiques.

## Alternatives
- Bromite : reprend des patches et vise Android.
- Iridium Browser : autre dérivé orienté vie privée, source de patches.

## Pour toi
À ignorer pour le métier : un choix de navigateur personnel, sans apport pour data ou MLOps.

