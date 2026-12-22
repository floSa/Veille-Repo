---
schema: 1
depot: ray-x/lsp_signature.nvim
source_readme_sha: 3e47abfc694611d8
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

# ray-x/lsp_signature.nvim

> Plugin Neovim affichant la signature de fonction pendant la saisie.

## Le problème
Certains plugins de complétion n'affichent pas l'aide de signature.

## Ce que ça fait vraiment
Interroge le serveur LSP de façon asynchrone et affiche la signature en fenêtre flottante ou texte virtuel.
Surligne le paramètre courant et permet de naviguer entre surcharges.
Peut alimenter la barre d'état.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["init.lua"] --> HLP["helper.lua"]
  INIT --> CA["codeaction.lua"]
  SPEC["signature_spec.lua"] --> INIT
  MIN["minimal.vim"] --> INIT
  MK["Makefile"] --> SPEC
```

## Essayer
```bash
# Lazy.nvim
# { "ray-x/lsp_signature.nvim", event = "InsertEnter", opts = {} }
```

## Coût et pièges
Neovim 0.10 ou plus et un serveur LSP configuré. Les emojis peuvent mal s'afficher selon le terminal.

## Ce que ce n'est pas
Pas un moteur de complétion. Aucun raccourci par défaut.

## Alternatives
- completion-nvim : cité comme inspiration.

## Pour toi
À ignorer sauf si tu codes sous Neovim : simple confort d'éditeur.

