---
schema: 1
depot: MorpheApp/morphe-manager
source_readme_sha: 41bb449fae3d1626
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# MorpheApp/morphe-manager

> **Application Android** qui modifie localement YouTube, YouTube Music et Reddit pour retirer les publicités.

## Le problème
Les publicités et mécanismes d'attention de ces applications gênent l'usage.

## Ce que ça fait vraiment
On choisit l'application, on fournit son APK, et les correctifs sont appliqués sur le téléphone, sans root.
Mode simple en un geste ou mode expert sur plus de 100 correctifs.
Accepte des sources de correctifs tierces et propose plusieurs modes d'installation.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src interface"] --> PC["patcher-core/src"]
  APP --> DB["app/schemas"]
  SRC["Sources de correctifs"] --> APP
  PC --> APK["APK modifié"]
  BS["buildSrc"] --> APP
```

## Essayer
Aucune commande documentée : installer depuis morphe.software puis suivre l'assistant.

## Coût et pièges
Gratuit. Modifier ces applications va probablement contre leurs conditions d'usage.
Une source de correctifs tierce exécute du code dans l'application produite.

## Ce que ce n'est pas
Pas un client officiel ni un bloqueur réseau. Fondé sur ReVanced Manager et URV.

## Alternatives
Aucune alternative proposée au choix ; ReVanced Manager est la base citée.

## Pour toi
À ignorer, car c'est un usage personnel à risque contractuel, sans apport technique pour la data.

