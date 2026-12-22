---
schema: 1
depot: WinNative-Emu/WinNative
source_readme_sha: 974b81e29c54e119
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft, archivé]
verdict: ignorer
---

# WinNative-Emu/WinNative

> **Application Android qui exécute des jeux Windows et des consoles rétro.**

## Le problème
Les jeux PC x86_64 ne tournent pas nativement sur un téléphone Android.

## Ce que ça fait vraiment
Exécute des jeux Windows sur Android, dans la lignée de Winlator.
Intègre Dolphin, ARMSX2 et des cœurs libretro, plus de la génération d'images.
Quatre variantes changent le nom de paquet pour forcer des modes de performance.

## Comment c'est branché
```mermaid
flowchart TD
  N3["tools/linuxfs"] --> A1["app/src"]
  N1["audio_plugin"] --> A1
  N2["android_sysvshm"] --> A1
  A1 --> E1["dolphin/vendored"]
  A1 --> E2["armsx2/src"]
  A1 --> A3["framegen/src"]
```

## Essayer
Aucune commande documentée : installer l'APK des releases, laisser l'ImageFS s'installer, ajouter des jeux.

## Coût et pièges
Gratuit. Le dépôt est archivé, donc sans suite attendue. Des variantes usurpent le nom d'autres applications pour obtenir plus de fréquence.

## Ce que ce n'est pas
Ce n'est pas un projet maintenu ni une promesse de compatibilité par jeu. Les jeux ne sont pas fournis.

## Alternatives
- brunodev85 (Winlator) : la base citée dans les crédits, sans nom de dépôt précis.

## Pour toi
Ignorer, car c'est de l'émulation de jeux sur un dépôt archivé.

