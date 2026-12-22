---
schema: 1
depot: lysyi3m/macos-terminal-themes
source_readme_sha: 2b5a9aa19969cee8
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# lysyi3m/macos-terminal-themes

> **Collection de thèmes de couleurs** pour le Terminal.app de macOS.

## Le problème
Terminal.app propose peu de thèmes et les créer à la main est fastidieux.

## Ce que ça fait vraiment
Un fichier `.terminal` par thème dans `themes/`, avec captures.
Beaucoup sont portés depuis les schémas iTerm2.
Des scripts Swift convertissent les schémas et génèrent les aperçus.

## Comment c'est branché
```mermaid
flowchart TD
  CONV["iterm2terminal.swift"] --> TH["themes/*.terminal"]
  TH --> PREV["generate-preview.swift"]
  PREV --> READ["README et screenshots"]
  TH --> TERM["Terminal.app"]
```

## Essayer
Aucune commande documentée : cloner le dépôt, puis Terminal > Settings > Profiles > Import, et choisir un fichier.

## Coût et pièges
Gratuit, mais aucune licence déclarée. macOS peut bloquer un fichier téléchargé ; clic droit puis Open. La couleur doit être activée dans le shell.

## Ce que ce n'est pas
Ce n'est pas un terminal ni une configuration de shell.
Les thèmes par défaut de macOS ne sont pas inclus.

## Alternatives
- mbadolato/iTerm2-Color-Schemes : la collection d'origine, pour iTerm2.

## Pour toi
Ignorer : pur confort visuel, sans effet sur le travail.

