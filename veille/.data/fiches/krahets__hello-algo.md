---
schema: 1
depot: krahets/hello-algo
source_readme_sha: c2f9f6fa54522028
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# krahets/hello-algo

> **Livre d'introduction** aux structures de données et algorithmes, illustré et exécutable, pour débutants.

## Le problème
Les manuels d'algorithmique sont abstraits : sans animation ni code à lancer, le fonctionnement interne reste flou.

## Ce que ça fait vraiment
Un ouvrage avec explications animées et exemples dans une douzaine de langages, dont Python, Java, C++ et Go.
Chapitres : complexité, tableaux, piles, arbres, hachage, tas, tri, recherche, graphes, programmation dynamique, retour sur trace.
Le README est en chinois et la traduction est ouverte aux contributions.

## Comment c'est branché
```mermaid
flowchart TD
  reader(("Reader")) --> codes["codes/"]
  codes --> complexity["chapter_computational_complexity"]
  codes --> tree["chapter_tree"]
  codes --> sorting["chapter_sorting"]
  codes --> graph_["chapter_graph"]
  tree --> utils["common.hpp"]
```

## Essayer
Aucune commande documentée dans le README : les sources se lancent directement, sans procédure indiquée.

## Coût et pièges
Gratuit. La licence existe mais GitHub ne l'identifie pas : la lire avant de réutiliser des schémas ou du code.

## Ce que ce n'est pas
Pas une bibliothèque d'algorithmes pour la production ni un cours de machine learning. Le niveau est volontairement débutant.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Bon support pour réviser une structure précise avec ses exemples Python, ou pour le passer à un débutant ; rien qui touche à l'IA.

