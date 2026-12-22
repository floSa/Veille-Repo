---
schema: 1
depot: kanriapp/kanri
source_readme_sha: 78358b7240f04b70
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# kanriapp/kanri

> **Application** de bureau de tableaux Kanban, hors ligne et sans compte, pour l'usage personnel.

## Le problème
Les outils Kanban en ligne imposent un compte et gardent les données chez un tiers.

## Ce que ça fait vraiment
Colonnes et cartes avec texte riche, sous-tâches, échéances, étiquettes et thèmes.
Stocke tout dans un fichier `.json` local, importe depuis Trello et exporte pour sauvegarde.
Construite avec Nuxt et Tauri pour Windows, macOS et Linux.

## Comment c'est branché
```mermaid
flowchart TD
  B["pages/index.vue"] --> C["pages/kanban"]
  C --> D["Column.vue et Card.vue"]
  C --> H["composables/useBoard.ts"]
  H --> F["stores/boards.ts"]
  F --> G["stores/tauriStore.js"]
  G --> J["src-tauri/src"]
```

## Essayer
```bash
brew install kanriapp/cask/kanri
```

## Coût et pièges
Gratuit. Sur Apple Silicon, l'application non signée demande `xattr -cr /Applications/kanri.app`.
Le logo et le nom ne sont pas open source.

## Ce que ce n'est pas
Pas un outil d'équipe : aucune synchronisation cloud, et c'est un choix assumé.

## Alternatives
Aucune nommée dans le README hormis les services Kanban en ligne en général.

## Pour toi
À ignorer pour un métier data : bon petit outil d'organisation personnelle, mais sans apport technique pour le ML.

