---
schema: 1
depot: fluttergems/fluttergems
source_readme_sha: a760e2b21463043c
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# fluttergems/fluttergems

> **Point de contribution** au site Flutter Gems, annuaire de paquets pour développeurs Flutter.

## Le problème
Trouver un paquet Flutter par catégorie, et y faire référencer le sien.

## Ce que ça fait vraiment
Reçoit les propositions de paquets dans le tableau de `CONTRIB.md`.
Le README détaille le parcours : fork, ajout d'une ligne, puis pull request.
Les applications open source vont désormais dans un autre dépôt.
`hello.dart` n'est qu'un exemple.

## Comment c'est branché
Schéma simplifié tiré du code.
```mermaid
flowchart TD
  A["README.md"] --> B["CONTRIB.md tableau des paquets"]
  A --> C["hello.dart"]
  D[".gitignore"] --> A
  B --> E["Pull request"]
```

## Essayer
Aucune commande documentée : tout se fait depuis l'interface web de GitHub.

## Coût et pièges
Gratuit, avec un compte GitHub pour proposer un paquet.
Aucune licence déclarée sur le contenu.

## Ce que ce n'est pas
Ce n'est pas le code du site ni l'annuaire complet.
C'est uniquement la boîte de dépôt des contributions.

## Alternatives
- fluttergems/awesome-open-source-flutter-apps : pour les applications complètes.

## Pour toi
À ignorer, car cela ne sert qu'à publier un paquet Flutter.

