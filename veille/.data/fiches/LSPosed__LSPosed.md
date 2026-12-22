---
schema: 1
depot: LSPosed/LSPosed
source_readme_sha: 8c1c4e25aad6f89c
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# LSPosed/LSPosed

> **Framework de hooks** Android compatible Xposed, pour utilisateurs de téléphones rootés.

## Le problème
Changer le comportement d'une application oblige sinon à modifier son APK.

## Ce que ça fait vraiment
Injecte en mémoire un runtime ART via Magisk, qui charge des modules Xposed.
Une application de gestion règle la portée de chaque module et affiche les journaux.
Désactiver le module et redémarrer rétablit le système.

## Comment c'est branché
```mermaid
flowchart TD
  M["Magisk / Riru"] --> L["Main.java loader"]
  L --> S["Startup.java"]
  S --> B["LSPosedBridge.java"]
  B --> H["HookBridge.java"]
  A["Manager app"] --> D["Manager service"]
  D --> C["ConfigManager.java"]
```

## Essayer
Aucune commande documentée : installer Magisk v24+, puis LSPosed dans Magisk et redémarrer.

## Coût et pièges
Root requis, avec risque pour le système et la sécurité de l'appareil.
Les modules tiers agissent à l'intérieur d'autres applications.

## Ce que ce n'est pas
Pas un outil pour téléphone non rooté.
Seuls les rapports issus du dernier build de débogage sont acceptés.

## Alternatives
- EdXposed : dépôt d'origine du fork.

## Pour toi
À ignorer : personnalisation Android, sans rapport avec ton travail.

