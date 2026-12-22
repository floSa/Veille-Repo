---
schema: 1
depot: mattpocock/dictionary-of-ai-coding
source_readme_sha: 67071d37f01b6ab9
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# mattpocock/dictionary-of-ai-coding

> **Glossaire en anglais simple** du vocabulaire du codage assisté par IA, pour développeurs.

## Le problème
Jargon non expliqué : on ne comprend ni les factures, ni la dégradation du contexte, ni les écarts de comportement.

## Ce que ça fait vraiment
Définit modèle, paramètres, inférence, token, cache de préfixe, harnais, requête au fournisseur.
Chaque entrée explique le mécanisme, ses conséquences pratiques et un court dialogue d'usage.
Un script TypeScript assemble le README à partir d'un fichier par terme.

## Comment c'est branché
```mermaid
flowchart TD
  dict["dictionary/"] --> gen["internal/generate-readme.ts"]
  cur["internal/Curriculum.md"] --> gen
  tpl["internal/README.template.md"] --> gen
  gen --> readme["README.md"]
  hook[".husky/pre-commit"] --> readme
```

## Essayer
Rien à installer : le texte se lit dans le README. Pour le régénérer, l'en-tête indique :
```bash
npm run generate
```

## Coût et pièges
Gratuit à la lecture. Aucune licence détectée : la réutilisation du texte n'est pas autorisée explicitement.

## Ce que ce n'est pas
Ce n'est ni un outil ni un cours de machine learning : il vise l'usage des agents de code.
Le README renvoie aussi à la newsletter de l'auteur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À garder sous la main pour expliquer tokens, cache et harnais à une équipe ; tu connais sans doute déjà l'essentiel.

