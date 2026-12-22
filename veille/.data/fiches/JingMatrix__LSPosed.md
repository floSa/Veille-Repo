---
schema: 1
depot: JingMatrix/LSPosed
source_readme_sha: 34ca619df53b6b5a
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# JingMatrix/LSPosed

> **Framework Vector de hooking Android, hérité de LSPosed, via module Zygisk.**

## Le problème
Personnaliser des applications Android sans modifier leurs APK exige une couche d'instrumentation.

## Ce que ça fait vraiment
Injecte via Zygisk un moteur de hook ART, garde la compatibilité Xposed et propose l'API libxposed. Un gestionnaire dialogue avec un démon root par Binder.

## Comment c'est branché
```mermaid
flowchart TD
  M["manager/src"] --> MS["services/manager-service"]
  MS --> D["daemon/src"]
  Z["zygisk/src"] --> D
  Z --> N["native/src"]
  N --> X["xposed/src"]
  N --> L["legacy/src"]
```

## Essayer
Aucune commande documentée : installer le module via Magisk ou KernelSU puis redémarrer.

## Coût et pièges
Gratuit. Root et Zygisk obligatoires ; les builds issus de pull requests peuvent être dangereux.

## Ce que ce n'est pas
Pas un projet distinct de Vector : le README est le même. Il ne fournit pas les modules.

## Alternatives
- LSPosed et EdXposed : sources amont citées dans les crédits.

## Pour toi
Rien pour un profil data : outil de modification Android avec accès root.

