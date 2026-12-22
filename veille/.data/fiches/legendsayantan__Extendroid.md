---
schema: 1
depot: legendsayantan/Extendroid
source_readme_sha: 601066b960a0c6c0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# legendsayantan/Extendroid

> **Gestionnaire multitâche** Android à fenêtres flottantes redimensionnables, via Shizuku.

## Le problème
Android gère mal plusieurs applications côte à côte sur un petit écran.

## Ce que ça fait vraiment
Ouvre toute application en fenêtre popup à déplacer et redimensionner, réduit sans fermer avec aperçu en direct, garde les applications actives écran éteint. Accès distant Echo en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  LV["libs.versions.toml"] --> AB
  PG["proguard-rules.pro"] --> AB
  AB --> SRC["app/src"]
  AB --> APK["app/release/app-release.apk"]
```

## Essayer
Aucune commande documentée : installer l'APK et suivre la configuration sur l'écran d'accueil.

## Coût et pièges
Gratuit. Android 10 minimum et Shizuku obligatoire ; permission popup en plus sur Xiaomi.

## Ce que ce n'est pas
Ce n'est pas un mode bureau officiel d'Android. La branche `master` est une réécriture ; l'ancienne version est sur `legacy`.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : confort mobile sans intérêt pour un profil data.

