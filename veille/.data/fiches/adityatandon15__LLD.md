---
schema: 1
depot: adityatandon15/LLD
source_readme_sha: d8c04b6aae006115
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# adityatandon15/LLD

> **Code et notes** d'un cours vidéo de conception logicielle, en C++ et Java.

## Le problème
Les principes SOLID et les patterns restent abstraits sans code à lire à côté des vidéos.

## Ce que ça fait vraiment
Le dépôt range par leçon des exemples de principes SOLID et de patterns (stratégie, fabrique, observateur, état).
Il contient aussi des études de cas comme Tomato, MusicPlayerSystem et Chess.
Il accompagne une playlist gratuite de la chaîne Coder Army.

## Comment c'est branché
```mermaid
flowchart TD
  solid["Lecture 05 et 06 SOLID"] --> strat["Lecture 08 Strategy"]
  strat --> fact["Lecture 09 AbstractFactory"]
  fact --> obs["Lecture 12 Observer"]
  strat --> tomato["Lecture 11 Tomato"]
  obs --> chess["Lecture 37 Chess"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Sans licence, la réutilisation du code n'est pas autorisée par défaut.
Le dernier push date de juillet 2025.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque ni un cours autonome : les explications sont dans les vidéos.
Rien n'est en Python.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf pour réviser des patterns avant un entretien, car le contenu est en C++ et Java et dépend des vidéos.

