---
schema: 1
depot: linagora/twake-drive
source_readme_sha: f5f3a310324e9c0f
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# linagora/twake-drive

> **Gestionnaire** de fichiers web libre sur cozy-stack, alternative à Google Drive.

## Le problème
Stocker et partager ses fichiers chez un service propriétaire retire le contrôle sur les données.

## Ce que ça fait vraiment
Arborescence, envoi de fichiers et dossiers, partage par URL et entre instances, recherche.
Application React dont le métier est dans `src/modules`, construite par rsbuild.
Testée avec jest et des scénarios Playwright.

## Comment c'est branché
```mermaid
flowchart TD
  LIB["src/lib"] --> MOD["src/modules"]
  MOD --> CMP["src/components"]
  HK["src/hooks"] --> CMP
  RS["rsbuild.config.mjs"] --> MOD
  PLG["plugins/onlyoffice-scribe"] --> RS
  E2E["e2e/tests"] --> CMP
```

## Essayer
```sh
git clone https://github.com/linagora/twake-drive.git
cd twake-drive
yarn install
yarn watch
docker run --rm -it -p 8080:8080 -v "$(pwd)/build/drive":/data/cozy-app/drive cozy/cozy-app-dev
```

## Coût et pièges
Gratuit, mais l'application exige cozy-stack et la version de Node de `.nvmrc`. L'AGPL-3.0 s'applique aux services en réseau.

## Ce que ce n'est pas
Pas un serveur de stockage autonome : c'est l'interface.
Le README décrit le développement, pas l'exploitation en production.

## Alternatives
Non documenté dans le README.

## Pour toi
À surveiller si tu cherches à héberger des documents souverains pour un corpus, mais la dépendance à cozy-stack alourdit l'essai.

