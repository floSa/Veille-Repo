---
schema: 1
depot: TheOdinProject/ruby-exercises
source_readme_sha: 90c8d061c7aa8f21
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# TheOdinProject/ruby-exercises

> **Exercices Ruby avec tests préécrits, compagnons du cursus The Odin Project.**

## Le problème
Un débutant a besoin de vérifier ses solutions pendant qu'il suit les leçons.

## Ce que ça fait vraiment
Propose des exercices par thème, avec des tests RSpec qui guident vers la solution. Un script génère la structure d'un nouvel exercice ; les corrigés sont fournis à part et passent les mêmes tests.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/generate_exercise"] --> GEN["exercise_generator.rb"]
  GEN --> TPL["spec_helper.rb"]
  GEN --> EXO["exercises/"]
  SPEC["spec/"] --> EXO
  GEN --> SOL["solutions/"]
```

## Essayer
```bash
gem install rspec
rspec
rbenv rehash
```

## Coût et pièges
Ruby et RSpec à installer. Faire chaque dossier seulement quand la leçon le demande ; ne pas envoyer ses solutions en pull request.

## Ce que ce n'est pas
Ce n'est pas un cours autonome ni une bibliothèque Ruby.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un support d'apprentissage de Ruby, hors de la pile data et IA.

