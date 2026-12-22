---
schema: 1
depot: kosayoda/nvim-lightbulb
source_readme_sha: 6abf8dabb99c5860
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

# kosayoda/nvim-lightbulb

> **Plugin Neovim** qui affiche une ampoule quand une action de code LSP est disponible.

## Le problème
Les actions de code (correction, refactorisation) existent parfois sans aucun diagnostic visible.
Sans signal, on ne pense pas à les demander et on passe à côté.

## Ce que ça fait vraiment
Il interroge le serveur LSP à la position du curseur, puis signale les actions de code disponibles.
L'indicateur peut aller dans la colonne de signes, en texte virtuel, en fenêtre flottante, sur le numéro, la ligne ou la barre d'état.
On peut filtrer par type d'action, ignorer des clients LSP ou des types de fichiers, et afficher les code lens.

## Comment c'est branché
```mermaid
flowchart TD
  CF["lua/nvim-lightbulb/config.lua"] --> IN["lua/nvim-lightbulb/init.lua"]
  DO["doc/nvim-lightbulb.txt"] --> CF
  IN --> LS["requête LSP codeAction"]
  LS --> SG["colonne de signes"]
  LS --> VT["texte virtuel"]
  LS --> FL["fenêtre flottante"]
```

## Essayer
Aucune commande shell documentée. Avec lazy.nvim, ajouter `{ 'kosayoda/nvim-lightbulb' }`, puis :
```bash
# dans la configuration Neovim (Lua)
require("nvim-lightbulb").setup({
  autocmd = { enabled = true }
})
```

## Coût et pièges
Neovim 0.11 ou plus, et un serveur LSP déjà configuré.
L'autocommande est désactivée par défaut : sans `autocmd.enabled`, rien ne s'affiche.

## Ce que ce n'est pas
Ce n'est pas un menu d'actions de code ni un serveur LSP.
Il signale la disponibilité, il ne l'applique pas.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller seulement si tu codes dans Neovim, car le gain est un confort d'édition sans lien avec le métier data.

