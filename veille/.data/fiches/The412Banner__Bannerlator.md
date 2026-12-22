---
schema: 1
depot: The412Banner/Bannerlator
source_readme_sha: 16417203b9793f25
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# The412Banner/Bannerlator

> Fork personnel de Winlator pour lancer des jeux Windows sur des appareils Android.

## Le problème
Les jeux PC ne tournent pas sur Android sans couche de compatibilité et de traduction d'instructions.

## Ce que ça fait vraiment
Exécute des programmes Windows avec Wine ou Proton, Box64 ou FEX, et DXVK ou VKD3D.
Importe des bibliothèques Steam, Epic, GOG et Xbox, avec sauvegardes cloud et réglages par jeu.
Propose une interface pilotable à la manette.

## Comment c'est branché
```mermaid
flowchart TD
  DL["DownloadManagerActivity.kt"] --> CT["ContainerManager.java"]
  CT --> SE["GameSessionForegroundService"]
  SE --> PR["proot.c"]
  PR --> WN["Wine et Proton"]
  WN --> BX["Box64 et FEX"]
  WN --> VK["DXVK et VKD3D"]
```

## Essayer
Aucune commande documentée dans la partie lue : installer un des APK publiés.

## Coût et pièges
Client Linux Steam limité aux GPU Adreno, environ 755 Mo de runtime. L'auteur annonce n'offrir aucun support et développe avec l'aide de Claude.

## Ce que ce n'est pas
Ce n'est pas une version officielle de Winlator ni un produit généraliste : il est réglé pour le matériel de l'auteur.

## Alternatives
- star-emu/star : la base d'origine, archivée.

## Pour toi
À ignorer : émulation de jeux sur mobile, hors de ton périmètre.

