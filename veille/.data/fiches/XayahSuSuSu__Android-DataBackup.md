---
schema: 1
depot: XayahSuSuSu/Android-DataBackup
source_readme_sha: 3f0f5761efe312f1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# XayahSuSuSu/Android-DataBackup

> **Application libre de sauvegarde des données Android pour appareils rootés.**

## Le problème
Sans root, on ne peut pas sauvegarder entièrement les données des applications Android.

## Ce que ça fait vraiment
Sauvegarde avec root (Magisk, KernelSU, APatch), en multi-utilisateur.
Propose un envoi vers le cloud.
Le dépôt contient la version courante et une réécriture.

## Comment c'est branché
```mermaid
flowchart TD
  APP["source/app"] --> FEAT["source/feature"]
  FEAT --> CORE["source/core"]
  CORE --> NAT["source/native"]
  NAPP["source-next/app"] --> NNAT["source-next/native"]
  NAPP --> HID["source-next/hiddenapi"]
```

## Essayer
Aucune commande documentée dans le README : APK sur F-Droid, IzzyOnDroid ou les Releases.

## Coût et pièges
Gratuit sous GPL-3.0 ; le root est obligatoire.

## Ce que ce n'est pas
Pas une sauvegarde pour téléphone non rooté.
L'intégrité « à 100 % » annoncée n'est étayée par aucun détail dans le README.

## Alternatives
speed-backup : le script dont l'application est tirée.

## Pour toi
À ignorer : sauvegarde de téléphone, sans lien avec la data ou l'IA.

