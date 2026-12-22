---
schema: 1
depot: fineanmol/Hacktoberfest2024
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

# fineanmol/Hacktoberfest2024

> **Site statique d'entraînement** où les débutants ajoutent leur nom par pull request.

## Le problème
Un débutant ne sait pas comment faire sa première pull request.
Il lui faut un dépôt sans enjeu pour s'exercer.

## Ce que ça fait vraiment
Une page `index.html` affiche les contributeurs listés dans `contributors/contributorsList.js`.
On fork, on ajoute son nom, on ouvre une pull request.
Le README renvoie vers un nouveau dépôt Hacktoberfest 2026, celui-ci étant saturé de conflits.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.html"] --> C["site-config.js"]
  C --> M["site-meta.json"]
  P["page-ui.js"] --> U["contributors-ui.js"]
  U --> L["contributorsList.js"]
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
Les pull requests peuvent ne pas être fusionnées à cause des conflits annoncés.

## Ce que ce n'est pas
Ce n'est pas un projet logiciel utile au-delà de l'exercice.
Les commandes du README visent le dépôt 2026, pas celui-ci.

## Alternatives
- fineanmol/Annoying-submit-button : autre exercice Hacktoberfest du même auteur.

## Pour toi
À ignorer : exercice de premier pas sur Git, sans apport pour un profil qui maîtrise déjà les pull requests.

