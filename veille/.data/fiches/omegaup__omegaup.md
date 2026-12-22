---
schema: 1
depot: omegaup/omegaup
source_readme_sha: 4c0bd163fa2bb3df
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# omegaup/omegaup

> **Plateforme éducative de concours de programmation avec correction automatique.**

## Le problème
Enseigner la programmation à grande échelle demande de corriger et d'exécuter le code en sécurité.

## Ce que ça fait vraiment
Application web avec API PHP, base de données et concours, utilisée en Amérique latine. Le correcteur et le bac à sable sont dans d'autres dépôts. Des scripts gèrent cron, pipelines et workers IA.

## Comment c'est branché
```mermaid
flowchart TD
  WW["frontend/www"] --> SV["frontend/server"]
  SV --> DB["frontend/database"]
  CR["stuff/cron"] --> DB
  PL["stuff/pipelines"] --> SV
  AI["stuff/ai_editorial_worker"] --> SV
  DK["Dockerfile.frontend"] --> SV
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/YOURUSERNAME/omegaup
cd omegaup
corepack enable
pnpm install
pnpm test
```

## Coût et pièges
Environnement de développement lourd, décrit dans un guide à part. README annonçant BSD, non identifiée par GitHub.

## Ce que ce n'est pas
Ce dépôt seul n'évalue pas le code : il faut quark et omegajail. Ce n'est pas un kit d'installation rapide.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf pour enseigner ou contribuer ; les workers IA éditoriaux sont un cas à regarder par curiosité.

