---
schema: 1
depot: brunodev85/winlator
source_readme_sha: eefb236c457f0019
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

# brunodev85/winlator

> **Application Android** lançant des logiciels Windows x86_64 avec Wine et Box86/Box64.

## Le problème
Les jeux et programmes Windows ne tournent pas sur un téléphone ARM.

## Ce que ça fait vraiment
Fait tourner Wine avec traduction binaire Box86/Box64, des composants graphiques installables (DXVK, VKD3D, Turnip), un pont audio ALSA et des profils de commandes par jeu. L'installation se fait par APK.

## Comment c'est branché
```mermaid
flowchart TD
  APK["APK"] --> APP["app"]
  APP --> IN["input_controls"]
  APP --> W["Wine"]
  W --> B["Box86/Box64"]
  W --> DX["DXVK / VKD3D"]
  DX --> G["Turnip et graphismes Android"]
  W --> AL["android_alsa"]
```

## Essayer
Aucune commande documentée : télécharger `Winlator_11.2.apk` depuis les releases, puis attendre l'installation au lancement.

## Coût et pièges
Gratuit. La stabilité dépend du jeu et demande des réglages (préréglage Box64, variables d'environnement). APK installé hors magasin.

## Ce que ce n'est pas
Pas une compatibilité garantie : les jeux .NET ou Unity peuvent exiger des ajustements. Le code de `app` n'apparaît pas dans l'arborescence analysée.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car c'est un outil de jeu sur Android sans application data ou IA.

