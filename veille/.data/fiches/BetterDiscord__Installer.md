---
schema: 1
depot: BetterDiscord/Installer
source_readme_sha: c6a68230b6ffcfff
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# BetterDiscord/Installer

> **Installateur** graphique qui ajoute, répare ou retire BetterDiscord sur un client Discord.

## Le problème
Installer une modification de Discord à la main est fastidieux.

## Ce que ça fait vraiment
Application Wails (Go et Svelte) qui trouve les installations Discord, télécharge BetterDiscord et injecte ses fichiers. Windows, macOS et Linux.

## Comment c'est branché
```mermaid
flowchart TD
  UI["routes Svelte"] --> WJ["wailsjs Controller.js"]
  WJ --> CT["api/controller.go"]
  CT --> DI["discord/install.go"]
  DI --> INJ["discord/injection.go"]
  CT --> BI["betterdiscord/install.go"]
  BI --> DL["betterdiscord/download.go"]
```

## Essayer
```bash
winget install BetterDiscord.Installer
brew install --cask betterdiscord/tap/betterdiscord-installer
```

## Coût et pièges
Binaires non signés, donc avertissements du système. Sous Linux, les installations Snap sont impossibles.

## Ce que ce n'est pas
Pas un produit Discord : il modifie les fichiers du client, ce qui peut casser à chaque mise à jour.

## Alternatives
BetterDiscord CLI : pour un usage en ligne de commande.

## Pour toi
À ignorer : personnalisation d'un client de messagerie, sans lien avec la data.

