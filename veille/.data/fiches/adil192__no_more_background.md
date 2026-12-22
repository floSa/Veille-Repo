---
schema: 1
depot: adil192/no_more_background
source_readme_sha: a1a2103ce8c6de21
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

# adil192/no_more_background

> **Règle en un écran l'activité et les données en arrière-plan des applications Android.**

## Le problème
Désactiver l'arrière-plan application par application dans les réglages Android est très répétitif.

## Ce que ça fait vraiment
Liste les applications d'un appareil et permet de cocher lesquelles peuvent tourner ou consommer des données en arrière-plan. Fonctionne depuis Linux ou Windows via ADB, ou sur le téléphone avec Shizuku. Application Flutter.

## Comment c'est branché
```mermaid
flowchart TD
  MN["lib/main.dart"] --> CP["connect_page.dart"]
  CP --> AD["compute/adb.dart"]
  CP --> AP["apps_page.dart"]
  AP --> UL["use_app_list.dart"]
  UL --> AD
  AD --> RS["RootShellUtil.java"]
  AP --> TL["app_tile.dart"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/adil192/no_more_background.git
cd no_more_background
flutter pub get
flutter build linux
./build/linux/x64/release/bundle/no_more_background
```

## Coût et pièges
Gratuit. Sous Windows il faut installer `adb` ; sur Android, configurer Shizuku. Bloquer l'arrière-plan peut retarder des notifications.

## Ce que ce n'est pas
Il n'ajoute aucun réglage : tout se fait aussi à la main dans Android. Ce n'est pas un pare-feu ni un antivirus.

## Alternatives
Le réglage manuel dans Android, décrit par le README.

## Pour toi
À ignorer professionnellement : petit utilitaire personnel, pratique seulement si ta batterie souffre.

