---
schema: 1
depot: jaywcjlove/handbook
source_readme_sha: 69bc024a7f14eb4a
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# jaywcjlove/handbook

> **Carnet de notes techniques en chinois** sur CentOS, bases de données, front et outils.

## Le problème
Retrouver des notes pratiques sur des outils divers oblige à les réunir.

## Ce que ça fait vraiment
Rassemble des notes d'installation (CentOS, MySQL, Redis, Gitlab), des raccourcis clavier et des listes de liens.
Renvoie vers les autres dépôts de l'auteur, dont des tutoriels Docker, Nginx et Shell.
Le site est assemblé par `scripts/build.mjs`.
L'auteur avertit que l'exactitude n'est pas garantie.

## Comment c'est branché
```mermaid
flowchart TD
  N1["CentOS/CentOS.md"] --> D1["docs/CentOS"]
  N2["Redis notes"] --> D2["docs/Redis"]
  D1 --> CH["idoc.chapters.yml"]
  D2 --> CH
  CH --> CF["idoc.yml"]
  CF --> BD["scripts/build.mjs"]
```

## Essayer
Aucune commande documentée : on lit les notes.

## Coût et pièges
Aucune licence détectée : réutilisation non autorisée par défaut.
Une partie des notes porte sur des versions anciennes (CentOS 7, Swift 4.0).

## Ce que ce n'est pas
Pas une documentation vérifiée ni à jour.
La langue est le chinois.

## Alternatives
- jaywcjlove/reference : aide-mémoire rapides du même auteur.

## Pour toi
À ignorer : notes personnelles en chinois et en partie datées, peu rentables face aux documentations officielles.

