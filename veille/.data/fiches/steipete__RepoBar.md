---
schema: 1
depot: steipete/RepoBar
source_readme_sha: 500a14780dd01ee6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: surveiller
---

# steipete/RepoBar

> **Tableau de bord GitHub** dans la barre de menus macOS, pour les mainteneurs de plusieurs dépôts.

## Le problème
Suivre issues, PR, CI et versions de nombreux dépôts multiplie les onglets.

## Ce que ça fait vraiment
Affiche issues, PR, CI, versions, activité et quotas d'API par dépôt.
Relie les copies locales : branche, fichiers modifiés, avance et retard, synchronisation en avance rapide.
Cache SQLite, et une CLI `repobar` à sortie JSON.

## Comment c'est branché
```mermaid
flowchart TD
  M["Status Menu"] --> S["AppState.swift"]
  S --> G["GitHubClient.swift"]
  S --> C["Persistent Cache"]
  S --> L["Checkout Discovery"]
  A["Account Manager"] --> T["TokenStore.swift"]
  CLI["CLIEntry.swift"] --> G
```

## Essayer
```bash
brew install --cask repobar
repobar repos --sort prs --plain
repobar cache status --json
```

## Coût et pièges
macOS 15 minimum. Connexion GitHub requise ; les dépôts privés d'organisation demandent l'installation de la GitHub App ou un jeton.

## Ce que ce n'est pas
Pas un client Git complet.
Pas hors GitHub : ni GitLab ni Bitbucket ne sont cités.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si vous jonglez avec de nombreux dépôts sur Mac : la CLI JSON peut servir à des scripts de suivi.

