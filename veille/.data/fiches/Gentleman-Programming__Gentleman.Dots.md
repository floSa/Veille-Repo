---
schema: 1
depot: Gentleman-Programming/Gentleman.Dots
source_readme_sha: 88b5125db641c033
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Gentleman-Programming/Gentleman.Dots

> **Installateur** en mode texte d'un environnement de développement complet (éditeur, shell, terminal).

## Le problème
Monter Neovim, un shell, un multiplexeur et un terminal cohérents prend des heures.
La configuration se perd d'une machine à l'autre.

## Ce que ça fait vraiment
Une interface texte fait choisir Fish, Zsh ou Nushell, Tmux, Zellij ou Herdr, et un émulateur de terminal.
Installe une configuration Neovim avec LSP, ainsi que les CLI Claude Code et OpenCode.
Inclut un entraîneur Vim en forme de jeu.

## Comment c'est branché
```mermaid
graph TD
  I["Installateur"] --> A["Terminaux : Ghostty, Kitty, WezTerm, Alacritty"]
  I --> F["GentlemanFish, Zsh, Nushell"]
  I --> T["GentlemanTmux, Zellij"]
  I --> NV["GentlemanNvim"]
  A --> F
  F --> T
  F --> S["starship.toml"]
```

## Essayer
```bash
brew install Gentleman-Programming/tap/gentleman-dots
gentleman-dots
```

## Coût et pièges
Gratuit. Remplace des fichiers de configuration personnels : vérifier la sauvegarde proposée.
Windows exige WSL ; Termux demande une compilation locale.

## Ce que ce n'est pas
La couche IA (mémoire, compétences, agents) a été déplacée dans le projet séparé gentle-ai.
Ce sont les préférences d'un auteur, pas un standard.

## Alternatives
- gentle-ai : complément pour la couche IA, pas un remplacement.

## Pour toi
À surveiller : pratique pour équiper vite une machine WSL ou Linux, mais à essayer en machine jetable car il impose les choix d'un seul auteur.

