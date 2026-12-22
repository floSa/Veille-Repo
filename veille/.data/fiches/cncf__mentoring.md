---
schema: 1
depot: cncf/mentoring
source_readme_sha: 3e50201d085c5313
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# cncf/mentoring

> Ressources du mentorat CNCF, pour mentors et débutants du cloud natif.

## Le problème
Entrer dans les projets cloud natifs est difficile sans accompagnement ni cadre.

## Ce que ça fait vraiment
Il décrit les programmes LFX, Google Summer of Code et Outreachy, avec leur historique.
Des guides s'adressent aux mentors et aux mentorés.
Des scripts Node préparent les sessions et le tableau de suivi.

## Comment c'est branché
```mermaid
flowchart TD
  rd["README.md"] --> men["mentors/README.md"]
  rd --> mte["mentees/README.md"]
  rd --> lfx["lfx-mentorship"]
  terms["terms.yml"] --> sc["scaffold-term.js"]
  sc --> lfx
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit ; participer suppose de candidater aux programmes selon leurs calendriers.

## Ce que ce n'est pas
Pas un cours technique sur Kubernetes.
Pas un logiciel à déployer.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu veux encadrer ou être encadré : il n'y a pas d'outil MLOps ici.

