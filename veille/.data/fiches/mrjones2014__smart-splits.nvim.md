---
schema: 1
depot: mrjones2014/smart-splits.nvim
source_readme_sha: 06bff5b6605a444d
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# mrjones2014/smart-splits.nvim

> **Extension Neovim** qui redimensionne, déplace et échange les fenêtres, y compris entre panneaux de multiplexeur.

## Le problème
Le redimensionnement natif se pense en plus large ou plus étroit, et la navigation s'arrête au bord de Neovim.

## Ce que ça fait vraiment
Redimensionnement et déplacement par direction, échange de tampons, comportement configurable au bord, listes d'ignorés.
La version 3 délègue tmux, Zellij, Kitty, WezTerm et Ghostty à des extensions séparées selon `PROTOCOL.md`.

## Comment c'est branché
```mermaid
flowchart TD
  P["plugin/smart-splits.lua"] --> I["init.lua"]
  I --> M["move.lua"]
  I --> R["resize.lua"]
  M --> W["win.lua"]
  R --> W
  M --> B["backend.lua"]
```

## Essayer
```lua
return {
  'smart-splits-nvim/smart-splits.nvim',
  version = '^3.0.0',
}
```

## Coût et pièges
Neovim 0.11 minimum. La v3 casse la v2 : clés de config renommées et backends à installer à part.
Aucun raccourci n'est défini par défaut.

## Ce que ce n'est pas
Ce n'est pas un multiplexeur, et le coeur n'embarque aucun backend.
La détection automatique a disparu.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer sauf si tu travailles dans Neovim avec un multiplexeur, car c'est du confort d'éditeur sans effet sur ton travail data.

