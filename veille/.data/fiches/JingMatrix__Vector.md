---
schema: 1
depot: JingMatrix/Vector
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

# JingMatrix/Vector

> **Module Zygisk de hooking ART compatible Xposed, pour Android rooté.**

## Le problème
Modifier le comportement d'applications Android sans retoucher leurs APK demande un cadre d'instrumentation.

## Ce que ça fait vraiment
S'injecte via Zygisk, expose un démon par Binder et charge des modules qui posent des hooks en mémoire. Un gestionnaire administre modules et portées. Android 8.1 à 17 bêta.

## Comment c'est branché
```mermaid
flowchart TD
  Z["zygisk Main.kt"] --> B["BridgeService.kt"]
  B --> V["VectorService.kt"]
  V --> DB["ModuleDatabase.kt"]
  UI["MainActivity.kt"] --> DC["DaemonClient.kt"]
  Z --> H["HookBridge.kt"]
  H --> N["native_api.cpp"]
```

## Essayer
Aucune commande documentée : installer le module via Magisk ou KernelSU puis redémarrer.

## Coût et pièges
Gratuit. Exige un appareil rooté avec Zygisk ; les modules tiers accèdent aux applications ciblées.

## Ce que ce n'est pas
Pas un rootage ni un recueil de modules. Ses hooks en mémoire ouvrent un risque de sécurité réel.

## Alternatives
- LSPosed : projet amont, cité dans les crédits.

## Pour toi
Sans intérêt data ou IA, et il suppose un téléphone rooté.

