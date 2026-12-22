---
schema: 1
depot: poteto/hiring-without-whiteboards
source_readme_sha: 728246536dae8b4f
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# poteto/hiring-without-whiteboards

> **La liste des entreprises qui évitent les questions d'algorithmique de tableau blanc en entretien.**

## Le problème
Beaucoup d'entretiens testent des énigmes éloignées du travail quotidien.
On découvre le format du processus souvent trop tard.

## Ce que ça fait vraiment
Le README liste des entreprises avec lieux et description de leur processus : projet à la maison, programmation en binôme, discussion de code.
Des critères encadrent les ajouts, proposés par pull request.
On peut aussi retirer une entreprise dont l'expérience réelle contredit la fiche.

## Comment c'est branché
```mermaid
flowchart TD
  C["CONTRIBUTING.md"] --> R["README.md"]
  CR["CRITERIA.md"] --> R
  R --> REC["RECOMMENDATIONS.md"]
  P["package.json"] --> I["index.js"]
  I --> R
```

## Essayer
Aucune commande documentée : on parcourt la liste.

## Coût et pièges
Gratuit. Les descriptions viennent de contributeurs et peuvent être périmées.

## Ce que ce n'est pas
Ni une offre d'emploi ni une garantie sur le processus réel.
La liste ne couvre pas toutes les entreprises et penche vers les métiers du logiciel.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller en période de recherche d'emploi : quelques équipes data y figurent, mais il faut revérifier chaque processus.

