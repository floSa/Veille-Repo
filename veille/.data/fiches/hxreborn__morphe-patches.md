---
schema: 1
depot: hxreborn/morphe-patches
source_readme_sha: 9fc69554a0d26379
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# hxreborn/morphe-patches

> **Correctifs Morphe modifiant des applications Android : thèmes sombres, publicités, pistage, réglages.**

## Le problème
Beaucoup d'applications imposent publicités et pistage et n'offrent pas de thème noir pour écran AMOLED.

## Ce que ça fait vraiment
Publie 829 patchs pour environ 250 applications, à appliquer avec Morphe Manager.
Des extensions fournissent le code injecté.
La publication produit le bundle et la liste consultable.

## Comment c'est branché
```mermaid
flowchart TD
  SHA["extensions/shared"] --> PRO["extensions/proton"]
  PRO --> PAT["patches/src"]
  SHA --> OUT["extensions/outlook"]
  OUT --> PAT
  PAT --> REL[".releaserc"]
  REL --> BUN["patches-bundle.json"]
```

## Essayer
```bash
./gradlew buildAndroid
```

## Coût et pièges
Gratuit. Compiler demande Java 21, le SDK Android et un jeton GitHub `read:packages`. Modifier une application peut violer ses conditions et faire bannir le compte.

## Ce que ce n'est pas
Ce n'est pas un dépôt d'APK. L'auteur interdit le piratage d'applications ou d'abonnements payants, et ne garantit aucune compatibilité.

## Alternatives
Aucune alternative nommée comme remplaçante dans le README.

## Pour toi
Ignorer, car c'est de la personnalisation Android avec des risques de conditions d'usage, sans apport data.

