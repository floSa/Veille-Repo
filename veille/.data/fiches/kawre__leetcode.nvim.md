---
schema: 1
depot: kawre/leetcode.nvim
source_readme_sha: d6741212804ffd5e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# kawre/leetcode.nvim

> **Extension Neovim** pour résoudre les problèmes LeetCode sans quitter l'éditeur.

## Le problème
Alterner entre navigateur et éditeur casse la concentration pendant l'entraînement aux algorithmes.

## Ce que ça fait vraiment
Tableau de bord, énoncés formatés, problème du jour ou aléatoire.
Exécute et soumet le code depuis Neovim, avec cache des problèmes.
Gère vingt langages environ, dont Python3 et SQL non cité.

## Comment c'est branché
```mermaid
flowchart TD
  LL["lua/leetcode.lua"] --> CM["command/init.lua"]
  CM --> PA["page/menu.lua"]
  PA --> PK["picker"]
  PK --> QU["question.lua"]
  QU --> CN["console/init.lua"]
  CN --> RN["runner/init.lua"]
  RN --> QS["api/question.lua"]
```

## Essayer
Installation par lazy.nvim avec `"kawre/leetcode.nvim"`, puis :
```bash
nvim leetcode.nvim
```

## Coût et pièges
Neovim 0.9 ou plus, plenary, nui et un picker. La connexion se fait en copiant le cookie de session, qui peut expirer en période de forte charge.

## Ce que ce n'est pas
Pas un produit officiel LeetCode annoncé comme tel.
Pas d'exécution hors ligne : le code passe par leur API.

## Alternatives
Leetbuddy.nvim : cité dans les crédits comme projet voisin.

## Pour toi
À ignorer pour le travail : entraînement personnel aux entretiens, seulement utile si vous utilisez Neovim.

