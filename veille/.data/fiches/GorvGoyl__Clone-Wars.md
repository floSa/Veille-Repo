---
schema: 1
depot: GorvGoyl/Clone-Wars
source_readme_sha: b1fe3a0531f7f3bd
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# GorvGoyl/Clone-Wars

> **Annuaire de clones** et d'alternatives open source de sites connus, pour apprendre.

## Le problème
Trouver le code d'une application ressemblant à un service connu demande de fouiller GitHub.

## Ce que ça fait vraiment
Deux tableaux : des clones avec tutoriel, et des clones ou alternatives avec démo, dépôt et pile technique.
Les étoiles servent d'indice pour distinguer maquette et logiciel abouti.

## Comment c'est branché
Schéma simplifié d'après la structure de la liste.
```mermaid
flowchart TD
  R["README.md"] --> T["Clones with Tutorials"]
  R --> A["Clones and Alternatives"]
  T --> L["entrée de projet"]
  A --> L
  L --> D["démo"]
  L --> S["dépôt source"]
```

## Essayer
Aucune commande documentée : on consulte les tableaux ou le site gourav.io/clone-wars.

## Coût et pièges
Gratuit. Dernier push en août 2024 et l'auteur cherche un mainteneur : des liens sont probablement morts.

## Ce que ce n'est pas
Pas du code. La plupart des clones sont des maquettes d'interface non fonctionnelles.

## Alternatives
- meilisearch : cité comme alternative à Algolia.
- baserow : cité comme alternative à Airtable.

## Pour toi
Ignorer : liste d'inspiration web vieillissante, peu utile pour la data.

