---
schema: 1
depot: jamesward/easyracer
source_readme_sha: 840194d48ca24c2e
ecrite_le: 2026-12-22
nature: doc
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# jamesward/easyracer

> **Courses d'obstacles comparant la concurrence structurée entre langages, pour développeurs.**

## Le problème
Annulation, délais et libération de ressources se comparent mal d'un langage à l'autre sur des exemples jouets.

## Ce que ça fait vraiment
Un serveur de scénarios valide onze cas : courses de requêtes, hedging, 10 000 requêtes, échec total.
Des clients les implémentent en Scala, Kotlin, Java, Go, Python, Swift, Rust et d'autres.
Le tableau indique la couverture de chacun.

## Comment c'est branché
```mermaid
flowchart TD
  zio["scala-zio client"] --> es["EasyRacerServer.scala"]
  kt["kotlin-coroutines"] --> es
  go["go-stdlib/main.go"] --> es
  py["python-aiohttp/main.py"] --> es
  ag["agent_benchmark"] --> es
  es --> et["EasyRacerServerSpec.scala"]
```

## Essayer
```bash
docker run -it -p8080:8080 ghcr.io/jamesward/easyracer --debug
```

## Coût et pièges
Gratuit ; Docker pour le serveur, puis la chaîne d'outils du langage choisi.
Plusieurs clients Python ne couvrent qu'une partie des scénarios.

## Ce que ce n'est pas
Pas un benchmark de performance : il vérifie des comportements.
Pas une bibliothèque à importer.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller : référence utile pour écrire des appels concurrents à des API de modèles avec annulation et délais.

