---
schema: 1
depot: babalae/bettergi-scripts-list
source_readme_sha: cfdd0bf0a02acb1d
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# babalae/bettergi-scripts-list

> **Dépôt communautaire de scripts d'automatisation du jeu Genshin Impact pour BetterGI.**

## Le problème
Chaque joueur devrait réécrire ses routes de collecte et ses stratégies de combat.

## Ce que ça fait vraiment
Rassemble routes de collecte, scripts JavaScript, stratégies de combat et decks de cartes.
`repo.json` indexe le contenu.
Des règles de nommage et de revue encadrent les contributions, et le code de combat généré par IA est refusé.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["repo.json"] --> PA["repo/pathing"]
  IDX --> JS["repo/js"]
  IDX --> CB["repo/combat"]
  IDX --> TC["repo/tcg"]
  API["bettergi.d.ts"] --> JS
  UT["packages/utils"] --> JS
```

## Essayer
Aucune commande documentée : parcourir le dépôt en ligne sur bgi.sh.

## Coût et pièges
Gratuit, mais inutile sans BetterGI et le jeu. Automatiser un jeu en ligne peut exposer le compte à des sanctions ; le README n'en parle pas.

## Ce que ce n'est pas
Ce n'est pas le logiciel BetterGI lui-même. Aucune licence n'est déclarée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car ce sont des scripts de jeu, sans transfert vers la data ou le MLOps.

