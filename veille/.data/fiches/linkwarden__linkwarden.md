---
schema: 1
depot: linkwarden/linkwarden
source_readme_sha: 2813dd16022b0e23
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# linkwarden/linkwarden

> **Gestionnaire de marque-pages** collaboratif auto-hébergeable qui archive les pages, pour personnes et équipes.

## Le problème
Les articles utiles disparaissent du web et les favoris du navigateur se partagent mal.

## Ce que ça fait vraiment
Sauve chaque page en capture, PDF et HTML unique, propose lecture et annotations, collections, tags, recherche plein texte, droits par membre et clés d'API. Étiquetage par IA locale en option. Applications mobiles et extension navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["apps/extension"] --> WEB["apps/web"]
  MOB["apps/mobile"] --> RT["packages/router"]
  WEB --> PR["schema.prisma"]
  WK["apps/worker"] --> PR
  WK --> FS["packages/filesystem"]
  DK["docker-compose.yml"] --> WEB
  DK --> WK
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation d'installation et à la démo.

## Coût et pièges
Auto-hébergement gratuit mais à maintenir ; l'offre Cloud est sur abonnement. Le SSO est réservé aux utilisateurs Enterprise et auto-hébergés. AGPL-3.0 à considérer si tu modifies et exposes le service.

## Ce que ce n'est pas
Pas un simple service de favoris léger : il faut un serveur, une base et du stockage pour les archives.

## Alternatives
Non documenté.

## Pour toi
À surveiller pour constituer une veille d'équipe archivée et interrogeable par API, si l'auto-hébergement ne te rebute pas.

