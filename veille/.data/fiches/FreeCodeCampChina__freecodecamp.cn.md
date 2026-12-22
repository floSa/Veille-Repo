---
schema: 1
depot: FreeCodeCampChina/freecodecamp.cn
source_readme_sha: 75958e559695efb4
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# FreeCodeCampChina/freecodecamp.cn

> **Code et programme** de la version chinoise de freeCodeCamp, pour apprendre le web.

## Le problème
Apprendre le développement web sans parcours guidé ni projets concrets est décourageant.

## Ce que ça fait vraiment
Un cursus JavaScript dans le navigateur, avec quatre certifications : front, visualisation, back et full stack.
La dernière repose sur des projets pour des associations.
Le code ajoute offres d'emploi et connexion sociale.

## Comment c'est branché
```mermaid
flowchart TD
  C["client/index.js"] --> A["App.jsx"]
  S["server.js"] --> R["a-services.js"]
  R --> J["job.js"]
  R --> H["hikes.js"]
  SD["seed/index.js"] --> CH["challenge.js"]
  S --> AU["passport-providers.js"]
```

## Essayer
Aucune commande documentée dans le README : le site tourne sur freeCodeCamp.cn.

## Coût et pièges
Gratuit, avec compte. Le dépôt n'a pas été poussé depuis juillet 2023, et la pile (jQuery, Bootstrap) a vieilli.

## Ce que ce n'est pas
Pas le freeCodeCamp international actuel. Aucune installation locale n'est expliquée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : cursus web daté et destiné à un public sinophone.

