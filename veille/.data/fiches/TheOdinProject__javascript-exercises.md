---
schema: 1
depot: TheOdinProject/javascript-exercises
source_readme_sha: 01259667bc02cb40
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# TheOdinProject/javascript-exercises

> **Exercices JavaScript** testés avec Jest, pour les apprenants du cursus The Odin Project.

## Le problème
Apprendre un langage sans vérification automatique laisse le doute sur la justesse de sa solution.

## Ce que ça fait vraiment
Chaque exercice contient une consigne en Markdown, un fichier à compléter et des tests Jest.
On écrit le code, on lance le test, puis on réactive un à un les `test.skip`.
Un dossier de solutions fournit un exemple à consulter après coup. Des générateurs plop créent de nouveaux exercices.

## Comment c'est branché
```mermaid
flowchart TD
  P["plopFile.js"] --> W["generators/writeExercise.js"]
  P --> R["generators/writeReadme.js"]
  W --> JS["helloWorld.js"]
  R --> RD["README.md"]
  JS --> SP["helloWorld.spec.js"]
  SP --> SO["solution/helloWorld-solution.js"]
  PK["package.json jest"] --> SP
```

## Essayer
```bash
cd javascript-exercises
npm install
cd foundations/data_types_and_conditionals/01_helloWorld
npm test helloWorld.spec.js
```

## Coût et pièges
Gratuit, mais Node et npm sont requis, installés de préférence avec NVM. Il faut forker avant de travailler.

## Ce que ce n'est pas
Ni un cours autonome, les exercices suivant le cursus TOP, ni un dépôt où soumettre ses solutions : les PR de ce type sont fermées.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Utile seulement pour apprendre les bases de JavaScript, ce qui ne sert pas directement un profil data / IA centré sur Python.

