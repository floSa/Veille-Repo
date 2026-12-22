---
schema: 1
depot: valyala/fasthttp
source_readme_sha: 62f8ccaab121fa0d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# valyala/fasthttp

> **Implémentation HTTP en Go** pour serveurs et clients traitant des milliers de petites requêtes.

## Le problème
`net/http` alloue à chaque requête, ce qui pèse sous très forte charge.

## Ce que ça fait vraiment
Serveur et client qui réutilisent requêtes, réponses et goroutines via un pool de workers.
Comprend prefork, reuseport, fichiers statiques et compression.
Les auteurs annoncent jusqu'à 6 fois plus rapide côté serveur selon leurs propres benchmarks.

## Comment c'est branché
```mermaid
flowchart TD
  P["prefork.go"] --> S["server.go"]
  S --> W["workerpool.go"]
  S --> H["http.go"]
  C["client.go"] --> H
  C --> D["tcpdialer.go"]
  H --> E["header.go et uri.go"]
  Z["compress.go"] --> H
```

## Essayer
```bash
go get -u github.com/valyala/fasthttp
```

## Coût et pièges
API différente de `net/http`. Ne jamais garder de référence à `RequestCtx` après le retour du handler, sinon course de données.
Les conversions zéro allocation utilisent `unsafe`.

## Ce que ce n'est pas
Pas un remplacement transparent : les auteurs recommandent `net/http` dans la plupart des cas.
Pas de routeur intégré.

## Alternatives
- net/http : plus simple et couvre plus de cas.
- Fiber : framework de style Express bâti sur fasthttp.

## Pour toi
À surveiller : seulement si un service d'inférence en Go sature sur la couche HTTP, ce qui est rare face au coût du modèle.

