---
schema: 1
depot: Docile-Alligator/Infinity-For-Reddit
source_readme_sha: 49351c9d69dbec12
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Docile-Alligator/Infinity-For-Reddit

> **Client Reddit pour Android** en Java, sans publicité, pour utilisateurs mobiles.

## Le problème
Certains utilisateurs veulent consulter Reddit sans publicité, avec une navigation plus fluide que l'application d'origine.

## Ce que ça fait vraiment
Navigation, commentaires, votes, publication et édition de messages, notifications, défilement automatique. Distribué sur Google Play et GitHub, avec une version Patreon sans services Google ; une version iOS existe.

## Comment c'est branché
Schéma simplifié d'après le diagramme.
```mermaid
flowchart TD
  root["build.gradle"] --> appg["app/build.gradle"]
  appg --> src["app/src"]
  pro["proguard-rules.pro"] --> src
  aar["customtextview-2.1.aar"] --> src
  src --> meta["fastlane/metadata"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Compte Reddit nécessaire pour interagir ; le dépôt propose dons et version Patreon.

## Ce que ce n'est pas
Pas une application officielle de Reddit, et pas un outil de collecte de données.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : application de lecture, sans valeur pour collecter ou analyser des données.

