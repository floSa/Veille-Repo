---
schema: 1
depot: hypermodeinc/ristretto
source_readme_sha: cbe9e0c2db8ff62e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# hypermodeinc/ristretto

> **Un cache mémoire concurrent pour Go**, avec éviction selon le coût.

## Le problème
Un cache partagé entre de nombreuses goroutines souffre de contention et garde souvent les mauvaises entrées.

## Ce que ça fait vraiment
Admission TinyLFU et éviction SampledLFU, avec un coût par élément.
Les lectures passent par des tampons groupés ; la cohérence est éventuelle.
Des métriques optionnelles donnent débit et taux de réussite.

## Comment c'est branché
```mermaid
flowchart TD
  cache["cache.go"] --> store["store.go"]
  cache --> ring["ring.go"]
  cache --> pol["policy.go"]
  pol --> sketch["sketch.go"]
  store --> ttl["ttl.go"]
  sim["sim/sim.go"] --> cache
```

## Essayer
```bash
go get github.com/dgraph-io/ristretto/v2
```

## Coût et pièges
Gratuit ; Go 1.21 ou plus. Un `Set` sur une nouvelle clé peut être abandonné, et il faut `Wait()` avant de relire immédiatement.

## Ce que ce n'est pas
Ce n'est pas un cache distribué : un seul processus.
Ce n'est pas un stockage persistant.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer si tes services sont en Python ; à retenir pour un service Go d'inférence ou de features.

