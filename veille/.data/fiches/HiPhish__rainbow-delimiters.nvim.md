---
schema: 1
depot: HiPhish/rainbow-delimiters.nvim
source_readme_sha: 88a558a3279a0f90
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# HiPhish/rainbow-delimiters.nvim

> **Plugin Neovim** qui colore les délimiteurs imbriqués en alternance grâce à Tree-sitter.

## Le problème
Dans un code très imbriqué, repérer quelle parenthèse ferme quel bloc est pénible.

## Ce que ça fait vraiment
Applique des requêtes Tree-sitter propres à chaque langage, avec une stratégie globale ou locale. La configuration se surcharge globalement ou par type de fichier. C'est un fork de nvim-ts-rainbow2.

## Comment c'est branché
```mermaid
flowchart TD
  PL["rainbow-delimiters.lua"] --> SE["setup.lua"]
  SE --> CF["config.lua"]
  CF --> LB["lib.lua"]
  CF --> SG["strategy/global.lua"]
  CF --> SL["strategy/local.lua"]
  LB --> MT["match-tree.lua"]
  MT --> QU["queries/*.scm"]
```

## Essayer
Installer comme tout plugin Neovim. Pour lancer les tests :
```bash
ln -s .submodules .gitmodules
git submodule init
```

## Coût et pièges
Un parseur Tree-sitter par langage est requis. La compatibilité suit les versions récentes de Neovim.

## Ce que ce n'est pas
Pas un coloriseur syntaxique complet ni un vérificateur de parenthèses.

## Alternatives
Aucune en concurrence citée ; nvim-ts-rainbow2 est l'ancêtre remplacé.

## Pour toi
À surveiller si vous codez sous Neovim, pour le confort de lecture sur les structures imbriquées.

