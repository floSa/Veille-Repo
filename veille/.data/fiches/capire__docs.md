---
schema: 1
depot: capire/docs
source_readme_sha: dba819446919b905
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# capire/docs

> **Documentation officielle** du modèle de programmation applicative cloud de SAP, pour développeurs CAP.

## Le problème
Un framework d'entreprise est inutilisable sans documentation de référence à jour.
Les contributeurs ont besoin de la prévisualiser en local.

## Ce que ça fait vraiment
Contient les pages principales publiées sur cap.cloud.sap.
Le Markdown des dossiers cds, guides, java, node.js et tools est rendu par VitePress.
Un thème Vue personnalise l'affichage et un terrain de jeu CDS exécute des exemples dans le navigateur.
En local, les touches l puis o ouvrent la page sur localhost puis dans VS Code.

## Comment c'est branché
```mermaid
flowchart TD
PK["package.json"] --> CF[".vitepress/config.js"]
MN[".vitepress/menu.js"] --> CF
CD["cds/cdl.md"] --> MN
JV["java/index.md"] --> MN
CF --> TI[".vitepress/theme/index.ts"]
CF --> PI["cds-playground/index.js"]
```

## Essayer
```bash
git clone https://github.com/capire/docs
npm run setup
npm run start
```

## Coût et pièges
Gratuit ; Node nécessaire pour la prévisualisation locale sur le port 5173.
Des pages spécifiques SAP sont ajoutées à la publication et ne sont pas toutes ici.

## Ce que ce n'est pas
Pas le framework CAP lui-même.
Pas la totalité du site publié.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf mission sur SAP BTP, car la matière ne sert que les développeurs CAP.

