---
schema: 1
depot: TarteelAI/quranic-universal-library
source_readme_sha: 4ea7c78e638c71bd
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# TarteelAI/quranic-universal-library

> Système de gestion de contenu pour les données coraniques, destiné aux éditeurs et réutilisateurs.

## Le problème
Traductions, exégèses, audio et mises en page coraniques viennent de sources dispersées, difficiles à corriger et à versionner.

## Ce que ça fait vraiment
Application Ruby on Rails avec administration Active Admin : gestion des traductions, tafsirs, audio et segments, écritures arabes, mises en page du mushaf, grammaire et morphologie. Elle versionne les contenus, gère les rôles, importe et exporte. Deux bases Postgres séparent le contenu coranique des données du CMS.

## Comment c'est branché
```mermaid
flowchart TD
  ADM["app/admin"] --> MOD["app/models"]
  CTRL["app/controllers"] --> MOD
  MOD --> DB["db/migrate et schema.rb"]
  IMP["lib/importer"] --> MOD
  MOD --> EXP["lib/exporter"]
  TASKS["lib/tasks"] --> EXP
  DOCK["docker-compose.yml"] --> NGX["docker/ nginx"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation en ligne.

## Coût et pièges
Code sous MIT. Il faut Ruby, deux bases Postgres et charger un dump du contenu coranique. Les droits des ressources distribuées sont à vérifier séparément.

## Ce que ce n'est pas
Ce n'est pas une application de lecture pour le grand public, ni une API prête à consommer : c'est l'outil d'édition. Les données s'obtiennent par les téléchargements du site.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Intéressant seulement pour un corpus arabe aligné audio-texte, à prendre par les jeux de données du site ; l'application Rails elle-même est à ignorer.

