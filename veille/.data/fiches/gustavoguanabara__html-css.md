---
schema: 1
depot: gustavoguanabara/html-css
source_readme_sha: 54a505d9cfe1a9f8
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# gustavoguanabara/html-css

> **Cours de HTML5 et CSS3** en portugais, avec PDF et exercices, pour débutants.

## Le problème
Un débutant lusophone manque de supports structurés avec des exemples exécutables.

## Ce que ça fait vraiment
Le dépôt réunit les PDF des leçons, le code des exercices et des défis.
Les exercices se consultent en direct via GitHub Pages, construit avec Jekyll.
Aucun serveur ni base de données : que des fichiers statiques.

## Comment c'est branché
```mermaid
flowchart TD
  Dev["Developer Local"] -->|push| Repo["GitHub Repo"]
  Config["_config.yml"] --> Jekyll["Jekyll SSG"]
  Repo --> Jekyll
  Jekyll --> Pages["GitHub Pages"]
  Ex["exercicios/index.html"] --> Repo
  Pages --> Browser["Learner Browser"]
```

## Essayer
Aucune commande documentée : lire les PDF et ouvrir les exercices depuis les liens du README.

## Coût et pièges
Gratuit. Le matériel est en portugais.
Le README exige de citer l'auteur et interdit la reprise en livre ou polycopié à but lucratif, en plus de la licence MIT affichée.

## Ce que ce n'est pas
Pas une bibliothèque ni un outil logiciel.
Pas une référence à jour du Web moderne.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un cours web débutant en portugais n'aide pas un travail data, IA ou MLOps.

