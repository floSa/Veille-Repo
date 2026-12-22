---
schema: 1
depot: Kuingsmile/PicList
source_readme_sha: 4f0271bea25a13b5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Kuingsmile/PicList

> Application de bureau pour téléverser des images et gérer des stockages cloud, issue de PicGo.

## Le problème
Héberger les images d'un document Markdown oblige à les envoyer à la main puis à recopier les liens.

## Ce que ça fait vraiment
Elle téléverse, parcourt, renomme et supprime des fichiers dans plusieurs stockages. Elle filigrane, compresse et convertit les images, et exécute des scripts. Elle reçoit les envois de Typora ou Obsidian par une API locale.

## Comment c'est branché
```mermaid
flowchart TD
  R["src/renderer"] --> P["src/preload"]
  P --> M["src/main"]
  S["src/shared"] --> M
  S --> R
  V["electron.vite.config.js"] --> M
  B["electron-builder.cjs"] --> W[".winget/manifests"]
```

## Essayer
```bash
winget install Kuingsmile.PicList
brew install piclist --cask
pnpm install --frozen-lockfile
pnpm dev
```

## Coût et pièges
Gratuit ; le stockage visé peut être facturé. Les identifiants cloud sont confiés à l'application.

## Ce que ce n'est pas
Ce n'est pas un hébergeur. La version Docker est un autre dépôt, PicList-Core.

## Alternatives
- PicGo : la base d'origine, plus simple pour le seul téléversement.
- PicList-Core : pour un serveur d'envoi sans interface.

## Pour toi
À ignorer : utile à la rédaction illustrée, mais sans rôle dans la gestion de données de modèles.

