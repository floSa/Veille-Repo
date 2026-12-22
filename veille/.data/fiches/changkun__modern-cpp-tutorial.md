---
schema: 1
depot: changkun/modern-cpp-tutorial
source_readme_sha: a37f885d2e90fab8
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# changkun/modern-cpp-tutorial

> **Livre en ligne** sur le C++ de C++11 à C++26, pour développeurs connaissant l'ancien C++.

## Le problème
Les nouveautés du C++ sont nombreuses et leur motivation reste obscure.

## Ce que ça fait vraiment
Présente les fonctionnalités par chapitre avec le contexte historique.
Fournit code d'exemple et exercices corrigés, en anglais et chinois.
Disponible en ligne, PDF, EPUB et site.

## Comment c'est branché
```mermaid
flowchart TD
  T["toc.md"] --> E["book/en-us"]
  E --> C["code/"]
  C --> X["exercises/"]
  M["Makefile"] --> P["pdf"]
  M --> W["website"]
  E --> P
```

## Essayer
```bash
make build
```

## Coût et pièges
Gratuit. La construction locale est conseillée avec Docker ; lire en ligne évite toute installation.

## Ce que ce n'est pas
Pas un cours pour débutants ni un traité de C++ avancé, l'auteur le précise.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu dois lire du C++ d'un moteur d'inférence, sinon non prioritaire.

