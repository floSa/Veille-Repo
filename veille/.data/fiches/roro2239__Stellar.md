---
schema: 1
depot: roro2239/Stellar
source_readme_sha: 33dbec8ce914139a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# roro2239/Stellar

> **Fork** de Shizuku donnant aux applications Android des API système via adb ou root.

## Le problème
Shizuku offre des permissions peu fines et un démarrage limité.

## Ce que ça fait vraiment
Lance un service privilégié, gère des permissions détaillées, peut redémarrer au boot avec un processus de garde, et reste compatible avec les applications Shizuku.

## Comment c'est branché
```mermaid
flowchart TD
  M["manager/src"] --> AI["shizuku/aidl"]
  API["api"] --> AI
  SK["shizuku/api"] --> AI
  AI --> SV["server/src"]
  G["settings.gradle"] --> SV
```

## Essayer
Aucune commande documentée ; intégration par la dépendance JitPack `com.github.roro2239:Stellar-API:latest.release`.

## Coût et pièges
Accès système donné à des applications tierces ; la survie du service dépend des réglages du téléphone.

## Ce que ce n'est pas
Ne donne pas le root et abandonne rish et Sui présents dans Shizuku.

## Alternatives
Shizuku (RikkaApps) : le projet d'origine.

## Pour toi
À ignorer : outil Android à privilèges élevés, sans usage data ou MLOps.

