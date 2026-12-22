---
schema: 1
depot: steipete/homebrew-tap
source_readme_sha: 4a250f4963a912bb
ecrite_le: 2026-12-22
nature: liste
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# steipete/homebrew-tap

> **Tap Homebrew** distribuant les outils en ligne de commande et applications macOS de Peter Steinberger.

## Le problème
Installer et mettre à jour ces outils à la main, un par un, est pénible.

## Ce que ça fait vraiment
Fournit des formules (par exemple `mcporter`, `oracle`, `peekaboo`) et des casks.
Un workflow met à jour les formules en vérifiant les sommes SHA-256 quand les assets sont fournis.
Un script génère des métadonnées JSON dans `api/cask`.

## Comment c'est branché
```mermaid
flowchart TD
  RM["README.md"] --> FO["Formula/oracle.rb"]
  RM --> FM["Formula/mcporter.rb"]
  RM --> CC["Casks/codexbar.rb"]
  CC --> AJ["api/cask/codexbar.json"]
  TU["test_update_formula.py"] --> FO
  TM["tap_migrations.json"] --> FM
```

## Essayer
```bash
brew tap steipete/tap
brew trust --tap steipete/tap
brew install steipete/tap/<name>
```

## Coût et pièges
Gratuit. Certains outils ont leurs propres permissions ou clés (voir `brew info`). La commande `trust` accorde la confiance à un tap tiers.

## Ce que ce n'est pas
Ce n'est pas le code des outils.
Des formules OpenClaw ont migré vers `openclaw/tap`.

## Alternatives
- openclaw/tap : accueille les formules migrées.

## Pour toi
À surveiller sur Mac : `mcporter` et `oracle` intéressent le travail avec agents, à installer individuellement.

