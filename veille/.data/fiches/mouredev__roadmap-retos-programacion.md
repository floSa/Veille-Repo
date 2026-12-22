---
schema: 1
depot: mouredev/roadmap-retos-programacion
source_readme_sha: 63797e8b266fdabc
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# mouredev/roadmap-retos-programacion

> **Parcours d'exercices de programmation en espagnol, avec solutions communautaires dans tout langage.**

## Le problème
Apprendre un langage sans progression ni corrigés mène à l'abandon.
Les exercices isolés ne construisent pas la logique.

## Ce que ça fait vraiment
Range des énoncés numérotés dans `Roadmap`, de la syntaxe à des sujets avancés.
Chacun peut déposer sa solution par pull request, classée par langage.
Un script calcule le classement des langages et des participants.

## Comment c'est branché
```mermaid
flowchart TD
  README["README.md"] --> R00["00 SINTAXIS"]
  R00 --> R01["01 OPERADORES"]
  R01 --> R02["02 FUNCIONES"]
  R02 --> SOL["ejercicio.md et solutions"]
  SOL --> STATS["stats.py et stats.json"]
```

## Essayer
```bash
git clone [TU-REPOSITORIO]
git checkout -b [EL-NOMBRE-DE-TU-RAMA]
```

## Coût et pièges
Gratuit ; des cours payants sur mouredev pro sont mis en avant.
Une pull request hors format est rejetée, et sans réponse sous deux semaines elle est fermée.

## Ce que ce n'est pas
Pas un cours complet ni un juge automatique.
Les solutions de la communauté ne sont pas toutes corrigées.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un profil confirmé : exercices de base, utiles seulement pour s'initier à un nouveau langage.

