---
schema: 1
depot: fineanmol/Hacktoberfest2025
source_readme_sha: a103bc5dcbd1930e
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# fineanmol/Hacktoberfest2025

> **Copie jumelle** du site d'entraînement Hacktoberfest du même auteur, pour débutants.

## Le problème
Comme son jumeau, il offre un terrain sans risque pour une première contribution.
Son contenu n'apporte rien de distinct.

## Ce que ça fait vraiment
Site statique : on ajoute son nom dans `contributors/contributorsList.js` par pull request.
`index.html` charge des scripts qui lisent `site-meta.json` et la liste, puis rendent la page.
README identique, qui pointe vers le dépôt 2026.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.html"] --> C["site-config.js"]
  C --> M["site-meta.json"]
  U["contributors-ui.js"] --> L["contributorsList.js"]
  P["page-ui.js"] --> U
  I --> R["render-docs.js"]
```

## Essayer
```bash
git clone https://github.com/fineanmol/Hacktoberfest2026.git
cd Hacktoberfest2026
git checkout -b my-new-branch
git push origin my-new-branch
```

## Coût et pièges
Un compte GitHub suffit.
Doublon : contribuer au dépôt actif plutôt qu'à celui-ci.

## Ce que ce n'est pas
Ce n'est pas un projet distinct ni une application.
Le nombre d'étoiles identique au jumeau ne mesure pas son usage.

## Alternatives
- fineanmol/Annoying-submit-button : autre exercice cité dans le README.

## Pour toi
À ignorer : doublon d'un exercice pour débutants, sans rien à apprendre côté data.

