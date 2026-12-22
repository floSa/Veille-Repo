---
schema: 1
depot: nvim-lua/plenary.nvim
source_readme_sha: e5aa24a2e57abb98
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# nvim-lua/plenary.nvim

> Boîte à outils Lua pour les auteurs de plugins Neovim : asynchrone, processus, chemins, tests.

## Le problème
Chaque plugin réécrit les mêmes fonctions utilitaires et gère l'asynchrone à coups de rappels.

## Ce que ça fait vraiment
Offre des coroutines sur libuv, le lancement de processus, des chemins façon `pathlib` et un parcours de dossiers.
Fournit un harnais de tests de style busted, exécutant chaque fichier dans un Neovim séparé.
Ajoute détection de type de fichier, fenêtres flottantes et profilage.

## Comment c'est branché
```mermaid
flowchart TD
  PLUG["plugin/plenary.vim"] --> TH["test_harness.lua"]
  TH --> BUS["busted.lua"]
  BUS --> LUA["luassert"]
  JOB["job.lua"] --> ASY["async"]
  CURL["curl.lua"] --> JOB
  SCAN["scandir.lua"] --> PATH["path.lua"]
```

## Essayer
```bash
nvim --headless -c "PlenaryBustedDirectory tests/plenary/ {options}"
```

## Coût et pièges
Gratuit, inutilisable hors de Neovim.
Le projet annonce la fin de maintenance : correctifs critiques jusqu'au 30 juin 2026 seulement, puis archivage prévu.

## Ce que ce n'est pas
Pas un plugin à fonction visible : c'est une dépendance d'autres plugins.
Ne plus la choisir pour un nouveau développement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer comme choix neuf : elle reste une dépendance de plugins comme telescope, mais n'est plus maintenue.

