---
schema: 1
depot: ThePrimeagen/vim-be-good
source_readme_sha: b2771b3db81867b7
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# ThePrimeagen/vim-be-good

> **Plugin Neovim de mini-jeux** pour s'entraîner aux déplacements et commandes Vim.

## Le problème
Les mouvements Vim ne deviennent réflexes qu'avec de la répétition.

## Ce que ça fait vraiment
La commande `:VimBeGood` ouvre un menu ; le lanceur joue la partie choisie dans un tampon et note des statistiques.
Jeux : déplacements relatifs, `ci{`, chasse au curseur.

## Comment c'est branché
```mermaid
flowchart TD
  P["plugin/vim-be-good.vim"] --> INIT["init.lua"]
  INIT --> MENU["menu.lua"]
  MENU --> RUN["game-runner.lua"]
  RUN --> BUF["buffer.lua"]
  RUN --> STAT["statistics.lua"]
  RUN --> REL["games/relative.lua"]
```

## Essayer
```bash
docker run -it --rm brandoncc/vim-be-good:stable
```

## Coût et pièges
Gratuit ; Neovim 5.x exigé par le README, à jouer dans un fichier vide. L'image Docker est tierce.

## Ce que ce n'est pas
Pas un cours Vim ; l'auteur prévient que le code a été écrit en direct sans soin.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Distraction utile pour progresser sous Vim, sans lien avec la data et non maintenue.

