---
schema: 1
depot: accordproject/techdocs
source_readme_sha: 21f876627f691083
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: ignorer
---

# accordproject/techdocs

> **Documentation technique** d'Accord Project, contrats intelligents, générée avec Docusaurus.

## Le problème
Les développeurs de contrats numériques ont besoin d'une référence unique et versionnée.

## Ce que ça fait vraiment
Contient les pages Markdown et les versions archivées publiées sur docs.accordproject.org.
`build_api_md.sh` génère les références d'API depuis le code.

## Comment c'est branché
```mermaid
flowchart TD
  DM["docs/accordproject.md"] --> SB["website/sidebars.js"]
  DE["docs/ergo-tutorial.md"] --> SB
  SB --> DCF["docusaurus.config.js"]
  VD["versioned_docs"] --> DCF
  JD["cicero-jsdoc.conf"] --> BA["build_api_md.sh"]
  BA --> DC["docs/ref-cicero-api.md"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, Apache-2.0. Projet sous l'égide de la Linux Foundation.

## Ce que ce n'est pas
Ce n'est pas le code des outils Accord.
Le README ne décrit presque pas le contenu technique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : domaine juridique et contrats, éloigné de la data et du MLOps.

