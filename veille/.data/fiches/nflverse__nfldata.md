---
schema: 1
depot: nflverse/nfldata
source_readme_sha: 42035b4ee0e54838
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# nflverse/nfldata

> **Jeux de données NFL en CSV et scripts R d'analyse pour amateurs de statistiques.**

## Le problème
Les données NFL propres et prêtes à analyser sont pénibles à rassembler.

## Ce que ça fait vraiment
Fournit matchs, choix de draft, échanges et équipes en CSV, avec des scripts R qui produisent graphiques et statistiques. `DATASETS.md` décrit les tables. Un tutoriel débutant est signalé.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> DS["DATASETS.md"]
  DS --> GM["data/games.csv"]
  DS --> DP["data/draft_picks.csv"]
  PL["code/plays.R"] --> PF["code/plays-functions.R"]
  PF --> GM
  WP["code/wpchart.R"] --> GM
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Aucune licence déclarée : la réutilisation n'est pas clairement autorisée. Le code s'appuie sur nflscrapR, prédécesseur de nflfastR.

## Ce que ce n'est pas
Ce n'est pas une API ni un paquet R installable. Couvre uniquement le football américain.

## Alternatives
Aucune comparaison ; le README crédite nflfastR et nflscrapR.

## Pour toi
À surveiller comme jeu d'exercice pour la modélisation sportive, sous réserve de la licence.

