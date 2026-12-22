---
schema: 1
depot: hcengineering/platform
source_readme_sha: 34b1f1912fa37961
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, Node, compte à créer, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# hcengineering/platform

> **Plateforme d'applications métier** (projets, CRM, chat, RH) auto-hébergée, pour équipes techniques.

## Le problème
Suivre projets, clients et discussions dans des outils séparés disperse l'information.
Les services hébergés imposent leurs conditions.

## Ce que ça fait vraiment
Monorepo Rush avec plugins d'interface, modèles, serveurs et services.
Les services tournent en conteneurs avec MongoDB, Elasticsearch et MinIO.
Un client d'API typé permet les intégrations.
Le README déclare ce dépôt gelé et le service hébergé arrêté.

## Comment c'est branché
```mermaid
flowchart TD
  RJ["rush.json"] --> PL["plugins/"]
  PL --> PK["packages/ui"]
  PL --> MD["models/"]
  MD --> FD["foundations/"]
  RJ --> SV["server/"]
  SV --> PD["pods/"]
  DV["dev/ docker-compose"] --> PD
```

## Essayer
```bash
npm install -g @microsoft/rush
rush install
rush build
sh ./scripts/fast-start.sh
```

## Coût et pièges
Node 20.11.0, Docker et un jeton GitHub Packages ; environ 35 Go de disque WSL pour un déploiement local.
Pas d'envoi d'e-mails en local.

## Ce que ce n'est pas
Plus un projet entretenu ici : le développement continue dans Platform-Collective/platform.
Pour seulement héberger, passer par huly-selfhost.

## Alternatives
- Platform-Collective/platform : dépôt désigné pour la suite.
- huly-selfhost : hébergement sans modifier le code.

## Pour toi
À ignorer sur ce dépôt : il est gelé, regarde le successeur si l'outil t'intéresse.

