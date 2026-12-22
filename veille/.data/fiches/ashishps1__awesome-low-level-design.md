---
schema: 1
depot: ashishps1/awesome-low-level-design
source_readme_sha: 34e36e1e8214d737
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# ashishps1/awesome-low-level-design

> **Recueil pédagogique** de conception objet et concurrence, pour préparer des entretiens techniques.

## Le problème
Les notions de conception objet sont éparpillées entre livres et blogs.
S'entraîner sur des problèmes d'entretien demande des énoncés et des corrigés.

## Ce que ça fait vraiment
Couvre les bases OOP, les principes SOLID, les patrons de conception, l'UML et la concurrence.
Propose des problèmes classés du facile au difficile, avec solutions dans plusieurs langages.
Chaque solution est indépendante, en mémoire, avec un point d'entrée de démonstration.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> O["oop/"]
  R --> P["design-patterns/"]
  R --> Q["problems/"]
  Q --> S["solutions/"]
  S --> PY["solutions/python"]
  S --> JA["solutions/java"]
```

## Essayer
Aucune commande documentée : on lit le README et on parcourt les dossiers.

## Coût et pièges
Gratuit, mais les cours liés sur AlgoMaster.io sont un produit de l'auteur.
La licence GPL-3.0 s'applique au code réutilisé.

## Ce que ce n'est pas
Pas une bibliothèque ni une architecture de référence : des exemples d'entretien, sans base de données ni services.
Pas de conception de systèmes distribués.

## Alternatives
- Awesome Design Patterns : liste dédiée aux patrons, citée en ressource.

## Pour toi
À surveiller : bon rappel de conception en Python pour un entretien, sans rien apporter à la mise en production de modèles.

