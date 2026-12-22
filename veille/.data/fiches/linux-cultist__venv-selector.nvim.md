---
schema: 1
depot: linux-cultist/venv-selector.nvim
source_readme_sha: 1ba0cd23d639063e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# linux-cultist/venv-selector.nvim

> **Plugin Neovim pour choisir l'environnement virtuel Python sans redémarrer l'éditeur.**

## Le problème
Passer d'un projet Python à l'autre dans Neovim laisse le LSP et le terminal sur le mauvais environnement.

## Ce que ça fait vraiment
Détecte venv, Poetry, Pipenv, Conda, Pyenv, Hatch, pipx et les métadonnées PEP 723 avec `uv`.
Configure le LSP, `VIRTUAL_ENV` ou `CONDA_PREFIX`, et le débogueur.
Mémorise le choix par espace de travail.

## Comment c'est branché
```mermaid
flowchart TD
  IN["init.lua"] --> SR["search.lua"]
  SR --> GU["gui.lua"]
  GU --> VN["venv.lua"]
  VN --> LS["lsp_gate.lua"]
  VN --> CA["cached_venv.lua"]
  VN --> LL["statusline/lualine.lua"]
```

## Essayer
Aucune commande shell documentée : ajouter `linux-cultist/venv-selector.nvim` à `lazy.nvim`, puis :
```bash
# dans Neovim : :VenvSelect
```

## Coût et pièges
Gratuit. Neovim 0.11 minimum, `fd` ou `fdfind` pour les recherches par défaut, et un sélecteur.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire d'environnements : il ne crée ni n'installe rien. Le Python du système n'est pas modifié.

## Alternatives
Aucun plugin concurrent nommé dans le README.

## Pour toi
Adopter si tu développes en Python sous Neovim, car cela évite les erreurs d'environnement entre projets.

