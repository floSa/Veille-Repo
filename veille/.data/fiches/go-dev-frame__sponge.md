---
schema: 1
depot: go-dev-frame/sponge
source_readme_sha: 954f4a94f35118bc
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# go-dev-frame/sponge

> **Générateur de services Go à partir de SQL ou Protobuf, pour développeurs backend.**

## Le problème
Écrire CRUD, routage et configuration de gouvernance pour chaque service est répétitif.
Les structures de projet divergent entre équipes.

## Ce que ça fait vraiment
Une interface locale lit une base ou des fichiers proto et génère un projet Gin ou gRPC en couches.
Le code s'appuie sur GORM, Redis, Kafka, Etcd ou Jaeger, chargés à la demande.
Il produit aussi la documentation Swagger et les scripts de déploiement.

## Comment c'est branché
```mermaid
flowchart TD
  cli["cmd/sponge"] --> api["api/ protos"]
  api --> rt["internal/routers"]
  rt --> hd["internal/handler"]
  rt --> sv["internal/service"]
  hd --> dao["internal/dao"]
  sv --> dao
  dao --> orm["pkg/sgorm"]
```

## Essayer
```bash
sponge run
```
L'installation préalable est décrite dans un guide externe ; puis `make docs` et `make run` dans le projet généré.

## Coût et pièges
Gratuit ; il faut Go et une base accessible.
La partie assistée par IA suppose un assistant tiers, son coût n'est pas documenté.

## Ce que ce n'est pas
Ce n'est pas un cadre qui écrit la logique métier.
Les promesses de productivité et les mesures de performance viennent des auteurs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer si tu sers tes modèles en Python : l'outil ne vaut que pour un backend Go.

