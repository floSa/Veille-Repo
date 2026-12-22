---
schema: 1
depot: kolunmi/bazaar
source_readme_sha: 0a1195c87bd9751b
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé, matière insuffisante]
verdict: ignorer
---

# kolunmi/bazaar

> **Magasin d'applications** Flatpak pour GNOME, dont le dépôt a déménagé sur GitLab.

## Le problème
Trouver et installer des applications Flatpak demande une interface de recherche et de suivi des installations.

## Ce que ça fait vraiment
D'après le code, une application GTK en C interroge Flathub et les dépôts Flatpak.
Elle propose recherche et vues éditorialisées, et installe via un gestionnaire de transactions et des workers.
Ce dépôt GitHub n'est plus tenu à jour depuis le 18 août 2026.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.c"] --> A["bz-application.c"]
  A --> W["bz-window.c"]
  A --> F["bz-flatpak-instance.c"]
  A --> T["bz-transaction-manager.c"]
  T --> D["bz-download-worker.c"]
  W --> S["bz-search-engine.c"]
  S --> H["bz-flathub-state.c"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Le code à jour, les tickets et les contributions sont sur gitlab.gnome.org/World/bazaar.

## Ce que ce n'est pas
Pas la source de référence : c'est une copie figée. Le README ne décrit ni fonctions ni installation.

## Alternatives
Aucun dépôt alternatif nommé dans le README, hors la nouvelle adresse GitLab.

## Pour toi
À ignorer ici : dépôt archivé, et un magasin d'applications de bureau n'apporte rien à un travail data.

