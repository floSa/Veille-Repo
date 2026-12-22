---
schema: 1
depot: pygame-community/pygame-ce
source_readme_sha: 78e1c9ca431dc52a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: surveiller
---

# pygame-community/pygame-ce

> **Fork communautaire de pygame** pour écrire jeux et applications multimédias en Python.

## Le problème
Gérer fenêtre, son, images et entrées directement avec SDL est fastidieux, et le pygame d'origine évoluait peu.

## Ce que ça fait vraiment
Des modules C sur SDL exposés en Python : dessin, polices, mixage, images, événements.
Les anciens développeurs principaux de pygame le maintiennent, avec des versions plus fréquentes.

## Comment c'est branché
```mermaid
flowchart TD
  MB["meson.build"] --> SRC["src_c : modules C"]
  BC["buildconfig"] --> MB
  SRC --> PY["src_py : paquet pygame"]
  SD["_sdl2"] --> PY
  TEST["test"] --> PY
```

## Essayer
```bash
python3 -m venv venv
source venv/bin/activate
pip install pygame-ce
python -m pygame.docs
```

## Coût et pièges
Gratuit, CPython 3.11 minimum. Le README annonce LGPL 2.1 alors que le catalogue ne voit pas de licence : à confirmer.
Ne pas l'installer à côté de `pygame` dans le même environnement sans vérifier.

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu complet avec éditeur.
La compilation depuis les sources demande les dépendances SDL.

## Alternatives
- pygame : le projet d'origine, si une dépendance l'exige.

## Pour toi
À surveiller pour des environnements de simulation ou de reinforcement learning avec rendu, parce qu'il s'installe par pip et reste simple.

