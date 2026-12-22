---
schema: 1
depot: apache/ozone-site
source_readme_sha: 8b16d99a4a4cac3a
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/ozone-site

> **Sources du nouveau site Apache Ozone**, construit avec Docusaurus, pour les utilisateurs et contributeurs.

## Le problème
La documentation d'un stockage distribué doit suivre plusieurs versions publiées.
Un site sans versionnage mélange les comportements de versions différentes.

## Ce que ça fait vraiment
docs contient la version courante, versioned_docs garde un instantané par version.
docusaurus.config.js assemble documentation, blog et pages React.
progress.sh estime le nombre de pages encore en cours de rédaction.

## Comment c'est branché
```mermaid
flowchart TD
  DOCKER["Dockerfile et compose.yml"] --> CFG["docusaurus.config.js"]
  CFG --> DOCS["docs"]
  CFG --> BLOG["blog"]
  CFG --> PAGES["src/pages"]
  VJSON["versions.json"] --> VDOC["versioned_docs"]
  DOCS --> VDOC
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation de Docusaurus.

## Coût et pièges
Des pages sont encore en développement. La branche asf-site porte les artefacts de déploiement, pas les sources.

## Ce que ce n'est pas
Ce n'est pas le code d'Apache Ozone.
Ce n'est pas un gabarit de site à réutiliser.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer comme dépôt : si tu évalues Ozone pour un lac de données, lis le site publié, pas ses sources.

