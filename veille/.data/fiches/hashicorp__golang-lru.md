---
schema: 1
depot: hashicorp/golang-lru
source_readme_sha: 2868872fe74752a3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# hashicorp/golang-lru

> **Cache LRU** de taille fixe et sûr en concurrence, pour les programmes Go.

## Le problème
Un cache sans limite finit par saturer la mémoire. Écrire une éviction correcte et thread safe est plus délicat qu'il n'y paraît.

## Ce que ça fait vraiment
Fournit un cache LRU générique protégé par un verrou.
Propose des variantes 2Q, ARC et à durée de vie (`expirable`).
`simplelru` offre la version sans synchronisation.
Basé sur le cache de Groupcache.

## Comment c'est branché
```mermaid
flowchart TD
  LRU["lru.go"] --> SIMPLE["simplelru/lru.go"]
  Q2["2q.go"] --> SIMPLE
  ARC["arc/arc.go"] --> SIMPLE
  SIMPLE --> IFACE["lru_interface.go"]
  SIMPLE --> LIST["internal/list.go"]
  EXP["expirable_lru.go"] --> LIST
```

## Essayer
Aucune commande documentée. Le README donne un exemple avec `lru.New[int, any](128)` après import de `github.com/hashicorp/golang-lru/v2`.

## Coût et pièges
Gratuit, sous MPL-2.0 : les fichiers modifiés doivent rester sous cette licence. Le cache vit dans la mémoire du processus.

## Ce que ce n'est pas
Ce n'est pas un cache distribué ni persistant. Il ne partage rien entre plusieurs instances d'un service.

## Alternatives
Aucune alternative nommée dans le README, Groupcache étant seulement la source d'inspiration.

## Pour toi
À ignorer hors développement Go : en Python, la mise en cache passe par d'autres outils, et la brique n'a rien de propre à la data.

