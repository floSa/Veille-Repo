---
schema: 1
depot: nvimdev/lspsaga.nvim
source_readme_sha: 5ff4be55b001a0ae
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante]
verdict: ignorer
---

# nvimdev/lspsaga.nvim

> Greffon Neovim qui habille les fonctions LSP de fenêtres flottantes.

## Le problème
L'interface LSP native de Neovim est minimale.

## Ce que ça fait vraiment
D'après le code : actions, recherche de références, survol, renommage, diagnostics et plan des symboles dans des fenêtres dédiées.

## Comment c'est branché
```mermaid
flowchart TD
  P["plugin/lspsaga.lua"] --> I["init.lua"]
  I --> C["command.lua"]
  C --> A["codeaction/init.lua"]
  C --> F["finder/init.lua"]
  A --> W["window.lua"]
```

## Essayer
Aucune commande documentée : le README renvoie au site.

## Coût et pièges
Gratuit ; suppose Neovim et des serveurs de langage déjà configurés.

## Ce que ce n'est pas
Ce n'est pas un serveur de langage. Le README ne documente ni l'usage ni les prérequis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : confort d'éditeur, et le README ne permet pas de juger sans aller lire le site.

