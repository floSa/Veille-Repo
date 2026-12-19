---
schema: 1
depot: alpinelinux/docker-alpine
source_readme_sha: c9cd42ce0bf6c529
ecrite_le: 2026-12-19
nature: outil
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# alpinelinux/docker-alpine

> Image Docker officielle d'Alpine Linux, d'environ 5 Mo, pour construire des conteneurs légers.

## Le problème
Les images de base courantes (ubuntu, debian) sont lourdes et allongent les builds et les téléchargements.

## Ce que ça fait vraiment
Fournit une image minimale avec le gestionnaire de paquets `apk` et un dépôt de paquets bien fourni. Le README compare un Dockerfile ubuntu (169 Mo, 28 s) à un Dockerfile alpine (41 Mo, 4 s). Le dépôt contient le Dockerfile et des scripts d'automatisation, avec tests Bats et Busted.

## Comment c'est branché
```mermaid
flowchart TD
  FL["fetch-latest-releases.lua"] --> PB["prepare-branch.sh"]
  PB --> DF["Dockerfile"]
  DI[".dockerignore"] --> DF
  SPEC["tests/fetch-latest-releases_spec.lua"] -.-> FL
  BATS["tests/common.bats"] -.-> DF
  RD["README.adoc"] --> US["docs/usage.adoc"]
```

## Essayer
```bash
docker run alpine apk add --no-cache nodejs
```
```dockerfile
FROM alpine:3.16
RUN apk add --no-cache mysql-client
ENTRYPOINT ["mysql"]
```

## Coût et pièges
Gratuit, Docker requis. Les chiffres du README datent de 2019 pour les sorties de commande. Alpine n'est pas dans la liste des prérequis car c'est l'image elle-même.

## Ce que ce n'est pas
Pas un système complet : c'est une base minimale. Le README ne traite pas de la compatibilité des binaires précompilés avec cette image.

## Alternatives
progrium/busybox : image BusyBox plus petite mais avec un index de paquets pauvre, selon le README. ubuntu et debian : bases plus lourdes.

## Pour toi
À adopter : base légère pour tes conteneurs de services ML, à condition de vérifier que tes dépendances Python compilées s'y installent.

