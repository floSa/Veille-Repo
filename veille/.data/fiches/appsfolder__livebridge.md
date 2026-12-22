---
schema: 1
depot: appsfolder/livebridge
source_readme_sha: 93978179d640e355
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# appsfolder/livebridge

> **Application Android** qui convertit les notifications ordinaires en Live Updates sur Android 16.

## Le problème
Beaucoup d'applications n'exploitent pas les Live Updates d'Android 16.
Le suivi d'une course ou d'une livraison reste une simple notification.

## Ce que ça fait vraiment
Elle lit les notifications et transforme les barres de progression en Live Updates.
Elle détecte taxis, livraisons ou météo, extrait les codes à usage unique et affiche une navigation en îlot.
Le filtrage et la présentation se règlent par application, avec des dictionnaires d'analyse.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> SCR["lib/screens"]
  SCR --> WID["lib/widgets"]
  SCR --> MOD["lib/models"]
  MOD --> NAT["android/app Kotlin natif"]
  GR["android/build.gradle.kts"] --> NAT
  TST["test/"] --> MOD
```

## Essayer
```bash
flutter pub get
flutter run
flutter build apk --release
```

## Coût et pièges
Gratuit, APK à installer en désactivant Play Protect, appareil Android 16 requis. Elle demande l'accès à toutes les notifications, codes à usage unique compris. La compilation demande Flutter 3.35.7.

## Ce que ce n'est pas
Pas compatible avec tous les fabricants : elle ne marche pas sur OriginOS chinois ni sur les appareils CMF.
Le développement est actif et le comportement varie selon le constructeur.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est un confort mobile sans rapport avec la data, et il exige des droits sensibles sur les notifications.

