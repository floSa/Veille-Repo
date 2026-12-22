---
schema: 1
depot: pybind/pybind11
source_readme_sha: da38b7d723ed718c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# pybind/pybind11

> **Bibliothèque C++ à en-têtes seuls** pour exposer du code C++ à Python, et inversement.

## Le problème
Écrire des extensions avec l'API C de Python est verbeux et propice aux fuites de références.

## Ce que ça fait vraiment
Déclare modules, classes et fonctions en quelques lignes ; les types sont déduits à la compilation.
Gère surcharges, exceptions, héritage, méthodes virtuelles, pointeurs intelligents et conteneurs STL.
Intègre NumPy et le protocole buffer, ce qui évite des copies avec Eigen.
Permet aussi d'embarquer Python dans un programme C++.

## Comment c'est branché
```mermaid
flowchart TD
  USR["code de liaison C++"] --> PB["pybind11.h"]
  PB --> OBJ["pytypes.h"]
  PB --> CAST["cast.h"]
  NP["numpy.h"] --> CAST
  STL["stl.h"] --> CAST
  PB --> CLS["detail/class.h"]
  CM["pybind11Tools.cmake"] --> USR
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux exemples Setuptools, Scikit-build et CMake.

## Coût et pièges
Gratuit, licence de type BSD à vérifier. Il faut un compilateur C++11 et CPython 3.9+, PyPy ou GraalPy.

## Ce que ce n'est pas
Pas un accélérateur automatique : il faut écrire le C++ et les liaisons.
Pas de bibliothèque d'exécution à lier, tout est dans les en-têtes.

## Alternatives
- Boost.Python : utile si un projet dépend déjà de Boost ou de très vieux compilateurs.

## Pour toi
À adopter si une boucle Python devient le goulot d'un pipeline ou d'une inférence, car c'est le pont direct vers du C++ avec NumPy.

