---
schema: 1
depot: CGAL/cgal
source_readme_sha: 39c6dd4833f22f09
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# CGAL/cgal

> **Bibliothèque C++** d'algorithmes de géométrie algorithmique, fiables et efficaces, pour développeurs.

## Le problème
Les calculs géométriques en flottants produisent des résultats faux sur les cas dégénérés.
Réécrire triangulations ou maillages est coûteux et risqué.

## Ce que ça fait vraiment
Fournit des paquets comme triangulations, enveloppes convexes, maillages 3D, opérations booléennes et squelettes droits.
Depuis la version 5.0, elle est en en-têtes seuls, sans compilation préalable.
Des types numériques exacts servent de socle aux noyaux.

## Comment c'est branché
```mermaid
flowchart TD
  N["Number_types"] --> K["Kernel_23"]
  K --> T["Triangulation_2"]
  K --> A["Arrangement_on_surface_2"]
  T --> M["Mesh_3"]
  A --> B["Boolean_set_operations_2"]
  I["Installation"] --> K
```

## Essayer
Aucune commande documentée ; le README renvoie au manuel et aux archives publiées deux fois par an.

## Coût et pièges
Licence non identifiée par GitHub, détaillée dans LICENSE.md : à lire avant tout usage commercial.
La disposition du dépôt Git diffère de celle des archives.

## Ce que ce n'est pas
Ce n'est pas un logiciel de CAO ni une bibliothèque Python.
La maîtrise demande des bases en géométrie algorithmique et en C++ générique.

## Alternatives
non documenté dans le README.

## Pour toi
À surveiller si tu touches au géospatial ou aux nuages de points 3D : référence solide, mais coût d'entrée C++ élevé.

