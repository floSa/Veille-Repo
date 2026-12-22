---
schema: 1
depot: TheAlgorithms/Go
source_readme_sha: 148bd57112a401f3
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# TheAlgorithms/Go

> **Collection pédagogique d'algorithmes** écrits en Go, pour apprendre ou réviser.

## Le problème
Trouver une implémentation lisible et testée d'un algorithme classique en Go prend du temps.

## Ce que ça fait vraiment
Un dossier par thème : tri, recherche, programmation dynamique, graphes, mathématiques, chiffrement, hachage, chaînes.
Un dossier séparé rassemble les structures de données.
Chaque fichier a son test voisin ; `go.mod` et `.golangci.yml` fixent module et lint.

## Comment c'est branché
```mermaid
flowchart TD
  GM["go.mod"] --> ALGO["dossiers d'algorithmes"]
  GL[".golangci.yml"] --> ALGO
  GP["graph"] --> HP["structure/heap"]
  SG["strings"] --> TR["structure/trie"]
  DY["dynamic"] --> MT["math"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, sous MIT. Il faut Go pour exécuter le code. Les implémentations sont pédagogiques, pas optimisées.

## Ce que ce n'est pas
Pas une bibliothèque de production : certains algorithmes le disent eux-mêmes (tableau dynamique à but éducatif, récursions exponentielles).
Plusieurs fonctions n'ont aucune description.

## Alternatives
- TheAlgorithms/Python : la même démarche en Python, plus proche d'un profil data.

## Pour toi
À ignorer sauf si tu apprends Go, car pour réviser les algorithmes la version Python de la même organisation te sert davantage.

