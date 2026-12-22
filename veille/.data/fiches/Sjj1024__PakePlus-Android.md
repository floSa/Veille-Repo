---
schema: 1
depot: Sjj1024/PakePlus-Android
source_readme_sha: a19da23972e22b28
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# Sjj1024/PakePlus-Android

> **Emballeur de sites web** en application légère, compilée dans le cloud par GitHub Actions.

## Le problème
Transformer un site ou un build web en application impose d'installer des chaînes de compilation lourdes.

## Ce que ça fait vraiment
Emballe une URL ou des fichiers statiques dans une application, avec injection de JavaScript.
L'outil fork un dépôt modèle sur ton compte et compile par GitHub Actions.
Le README décrit surtout PakePlus (Tauri, bureau) ; le rôle des dossiers Android reste incertain.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["scripts/ppconfig.json"] --> WK["ppworker.cjs"]
  WK --> GR["app/build.gradle.kts"]
  WWW["scripts/www"] --> SRC["app/src webview"]
  GR --> SRC
  LIB["libs.versions.toml"] --> GR
```

## Essayer
```bash
pnpm i
pnpm run dev
pnpm run build
```

## Coût et pièges
Il faut un jeton GitHub à droits larges (administration, contenus, actions).
Sur macOS l'application n'est pas signée et demande de retirer la quarantaine à la main.

## Ce que ce n'est pas
Pas un développement natif : c'est une page dans une webview.
Cacher l'adresse d'un site n'est pas une sécurité.

## Alternatives
Tauri 2, cité comme approche à environnement plus lourd.

## Pour toi
À ignorer, car emballer une démo ne justifie pas de confier un jeton aussi permissif.

