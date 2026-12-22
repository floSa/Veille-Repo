---
schema: 1
depot: pygame/pygame
source_readme_sha: 46602e2266deca9f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: surveiller
---

# pygame/pygame

> **Bibliothèque Python pour écrire des jeux et applications multimédias 2D au-dessus de SDL.**

## Le problème
Gérer fenêtre, dessin, son et entrées directement avec SDL demande du C.
Un débutant Python n'y arrive pas seul.

## Ce que ça fait vraiment
Dessine en 2D (images, rectangles, polygones), joue WAV, MP3 et OGG, lit clavier, souris et manettes.
Gère sprites et collisions, avec des jeux d'exemple inclus.
Code C sur SDL exposé en Python, NumPy optionnel.

## Comment c'est branché
```mermaid
flowchart TD
  SETUP["setup.py"] --> BC["buildconfig"]
  BC --> SC["src_c"]
  SC --> SP["src_py/__init__.py"]
  STUB["gen_stubs.py"] --> SP
  SP --> EX["examples"]
  SP --> TEST["test"]
```

## Essayer
```bash
pip install pygame
python3 -m pygame.examples.aliens
```

## Coût et pièges
Le README annonce la LGPL 2.1 (`docs/LGPL.txt`), mais le catalogue ne relève aucune licence : à confirmer.
Dernier push il y a plus d'un an.

## Ce que ce n'est pas
Pas un moteur de jeu avec éditeur ni 3D.
Pas orienté mobile ou web d'après le README.

## Alternatives
Aucune citée dans le README.

## Pour toi
Utile pour visualiser une simulation ou un environnement d'apprentissage par renforcement en 2D, en surveillant le rythme de maintenance.

