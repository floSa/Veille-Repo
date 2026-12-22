---
schema: 1
depot: fish-shell/fish-shell
source_readme_sha: 4522ac46f9f1192c
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# fish-shell/fish-shell

> **Shell interactif** avec coloration, suggestions et complétions sans configuration.

## Le problème
Bash et zsh demandent des réglages pour obtenir suggestions et complétions confortables.

## Ce que ça fait vraiment
Propose la suite de la commande pendant la frappe et colore la syntaxe.
Complétions, certaines générées depuis les pages de manuel.
Configuration via une page web avec `fish_config`.

## Comment c'est branché
```mermaid
flowchart TD
  IN["input.rs"] --> T["tokenizer.rs"]
  T --> P["parser.rs"]
  P --> A["ast.rs"]
  A --> E["exec.rs"]
  E --> B["src/builtins"]
  E --> F["src/fork_exec"]
  ENV["src/env"] --> E
```

## Essayer
```bash
brew install fish
sudo apt-add-repository ppa:fish-shell/release-4
sudo apt update
sudo apt install fish
```

## Coût et pièges
Gratuit. Sous Windows, passer par WSL, Cygwin ou MSYS2. Compiler demande Rust 1.85 et CMake 3.15.

## Ce que ce n'est pas
Pas compatible avec la syntaxe bash : des différences importantes existent, donc les scripts et `.bashrc` ne se transposent pas tels quels.

## Alternatives
bash et zsh : cités comme shells de fonctionnement proche.

## Pour toi
À surveiller : agréable en interactif, mais garde bash pour les scripts de CI et de conteneurs.

