---
schema: 1
depot: windwp/nvim-ts-autotag
source_readme_sha: 2962912498b709b9
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# windwp/nvim-ts-autotag

> **Greffon** Neovim qui ferme et renomme les balises HTML à l'aide de treesitter.

## Le problème
Fermer chaque balise à la main et renommer les deux moitiés d'une paire est fastidieux et source d'erreurs.

## Ce que ça fait vraiment
Ferme automatiquement une balise ouvrante et renomme la balise jumelle.
Couvre HTML, JSX, TSX, Vue, Svelte, Markdown, XML et d'autres.
La configuration se surcharge par type de fichier, avec des alias pour les langages non pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  P["plugin/nvim-ts-autotag.lua"] --> M["lua/nvim-ts-autotag.lua"]
  M --> CI["config/init.lua"]
  CI --> CF["config/ft.lua"]
  M --> IN["internal.lua"]
  IN --> UT["utils.lua"]
  TS["tests/specs"] --> IN
```

## Essayer
Aucune commande shell documentée. Le README donne un appel `require('nvim-ts-autotag').setup({...})` à placer dans la configuration Lua.

## Coût et pièges
Gratuit. Neovim 0.9.5 minimum et les analyseurs treesitter du langage installés.
L'ancienne configuration via `nvim-treesitter.configs` est dépréciée et disparaîtra en 1.0.0.

## Ce que ce n'est pas
Pas un serveur de langage ni un formateur.
Si un analyseur change ses noms de nœuds, les règles peuvent casser.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer côté data : confort d'édition web pour Neovim, à ajouter seulement si tu y écris du HTML ou du JSX.

