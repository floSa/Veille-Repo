---
schema: 1
depot: orbitalindex/awesome-space
source_readme_sha: d90bc489de570a73
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# orbitalindex/awesome-space

> **Liste de ressources spatiales** (code, API, données) pour curieux, ingénieurs et analystes.

## Le problème
Les données et outils spatiaux sont éparpillés entre agences, projets et sites.

## Ce que ça fait vraiment
Recense API astronomiques, logiciels, données d'observation de la Terre, exoplanètes, lancements et orbites.
Couvre aussi le matériel et les logiciels de satellites.
Un site Astro en fait un annuaire cherchable.

## Comment c'est branché
```mermaid
flowchart TD
  B["bin/reformat.rb"] --> A["README.md"]
  A --> D["source.ts"]
  D --> E["parse.ts"]
  E --> F["directory.ts"]
  F --> G["search.ts"]
  F --> H["pages/index.astro"]
```

## Essayer
Aucune commande documentée : parcourir le README.

## Coût et pièges
La liste est gratuite, certains services cités sont payants ou limités (STK, offres gratuites restreintes). Aucune licence déclarée.

## Ce que ce n'est pas
Pas un jeu de données ni une bibliothèque : seulement des liens.
La qualité et l'actualité de chaque entrée ne sont pas garanties.

## Alternatives
Awesome Space Autonomy : cité dans la liste, plus ciblé sur l'autonomie des engins.

## Pour toi
À consulter pour un projet de télédétection ou de données orbitales : elle pointe vers des archives et des modèles comme Moonshine ; sinon, rien à installer.

