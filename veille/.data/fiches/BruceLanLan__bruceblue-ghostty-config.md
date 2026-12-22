---
schema: 1
depot: BruceLanLan/bruceblue-ghostty-config
source_readme_sha: a518bf19a8507bd1
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante, mainteneur unique]
verdict: ignorer
---

# BruceLanLan/bruceblue-ghostty-config

> **Fichier de configuration** du terminal Ghostty pensé pour travailler avec Claude Code.

## Le problème
Régler découpages, zoom et thème d'un terminal prend du temps.

## Ce que ça fait vraiment
Fournit un `config` : Cmd+D pour scinder l'écran, Cmd+Shift+Entrée pour agrandir, thème Catppuccin Mocha avec flou et disposition conservée.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> CF["config"]
  RD["README.md"] --> CF
  CF --> GH["~/.config/ghostty/config"]
  GH --> TH["thème et raccourcis"]
```

## Essayer
```bash
brew install --cask claude-code starship fastfetch btop
```
Puis copier `config` dans `~/.config/ghostty/config` et recharger avec Cmd+Shift+virgule.

## Coût et pièges
Gratuit. Les raccourcis indiqués supposent macOS ; sauvegarder sa configuration avant de l'écraser.

## Ce que ce n'est pas
Pas un plugin ni une intégration à Claude Code.
Sans licence déclarée.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : quelques raccourcis à recopier si tu utilises Ghostty, pas de valeur au-delà.

