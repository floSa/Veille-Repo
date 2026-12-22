---
schema: 1
depot: lukas-reineke/indent-blankline.nvim
source_readme_sha: 151ad9d5e09df4f3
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

# lukas-reineke/indent-blankline.nvim

> **Extension Neovim** qui affiche des guides d'indentation et la portée courante du code.

## Le problème
Dans un fichier profondément imbriqué, on perd vite le niveau où l'on se trouve.

## Ce que ça fait vraiment
Affiche des guides en texte virtuel, sans masquage de caractères.
Met en évidence la portée des variables grâce à treesitter.
Permet couleurs multiples, fonds colorés et intégration avec rainbow-delimiters.
Se configure par `require("ibl").setup()`.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["ibl/init.lua"] --> CONF["ibl/config.lua"]
  INIT --> AUTO["autocmds.lua"]
  AUTO --> IND["indent.lua"]
  AUTO --> SCOPE["scope.lua"]
  IND --> VIRT["virt_text.lua"]
  SCOPE --> VIRT
  HL["highlights.lua"] --> VIRT
```

## Essayer
Aucune commande shell documentée ; avec lazy.nvim, déclarer le plugin puis `require("ibl").setup()`.

## Coût et pièges
Gratuit. Demande la dernière version stable de Neovim. La portée exige treesitter, et le soulignement peut nécessiter un réglage du terminal.

## Ce que ce n'est pas
Ce n'est pas un formateur de code. Il ne marche pas avec Vim classique, et la « portée » n'est pas le niveau d'indentation courant.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À installer seulement si tu codes dans Neovim ; c'est du confort d'éditeur, sans lien avec la data.

