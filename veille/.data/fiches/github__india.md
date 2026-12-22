---
schema: 1
depot: github/india
source_readme_sha: 05bc6e90bf444f30
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# github/india

> **Page** de ressources GitHub destinée à la communauté des développeurs en Inde.

## Le problème
Les programmes, événements et projets locaux sont dispersés.

## Ce que ça fait vraiment
Rassemble des liens sur les subventions, étudiants, startups et meetups. Les projets et mainteneurs proposés en YAML sont validés par un script avant d'alimenter un site.

## Comment c'est branché
```mermaid
flowchart TD
  C["CONTRIBUTING.md"] --> P["data/open-source/projects.yml"]
  V["website-pr-validation.rb"] --> P
  P --> W["website"]
  MT["maintainers.yml"] --> W
  R["README.md"] --> S["Students et Startups"]
```

## Essayer
Aucune commande documentée : tout se lit sur GitHub.

## Coût et pièges
Gratuit. Certaines informations sont datées (GitHub Universe 2022).

## Ce que ce n'est pas
Ni un logiciel ni une liste exhaustive des projets indiens.

## Alternatives
non documenté

## Pour toi
À ignorer : intérêt limité à la communauté indienne, sans contenu technique.

