---
schema: 1
depot: christopheradams/elixir_style_guide
source_readme_sha: f17961b5dc971949
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# christopheradams/elixir_style_guide

> **Guide de style communautaire** pour le langage Elixir, destiné aux développeurs de ce langage.

## Le problème
Sans conventions partagées, le code Elixir d'une équipe devient hétérogène et plus pénible à relire.

## Ce que ça fait vraiment
Un document unique, `README.md`, couvrant formatage, expressions, nommage, commentaires, modules, documentation, typespecs, structs, exceptions et tests.
Chaque règle est illustrée par des exemples préférés et non préférés.
Les règles de formatage sont appliquées automatiquement par le formateur officiel.
Des traductions existent, dont le français.

## Comment c'est branché
Schéma simplifié d'après l'architecture décrite.
```mermaid
flowchart TD
  PR["Pull request"] --> CONTRIB["CONTRIBUTING.md"]
  CONTRIB --> RD["README.md"]
  READER["Lecteur"] --> RD
  RD --> CODE["Code Elixir"]
  RAKE["Rakefile"] --> RD
```

## Essayer
Rien à installer. Une commande citée dans le guide :
```bash
git config --global core.autocrlf true
```

## Coût et pièges
GitHub ne détecte pas de licence ; le README renvoie à un lien Creative Commons à confirmer.
Dernier push en mai 2024.

## Ce que ce n'est pas
Pas un linter : rien n'est vérifié automatiquement par ce dépôt.
La section sur les expressions régulières est vide.

## Alternatives
- Aleksei Magusev's Elixir Style Guide : proche des conventions du cœur d'Elixir.
- Credo's Elixir Style Guide : appliqué par l'outil d'analyse statique Credo.

## Pour toi
À ignorer : ne sert que si tu écris de l'Elixir, langage hors de ta stack data et IA.

