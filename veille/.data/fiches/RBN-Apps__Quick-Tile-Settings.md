---
schema: 1
depot: RBN-Apps/Quick-Tile-Settings
source_readme_sha: ddcd2198738681f1
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# RBN-Apps/Quick-Tile-Settings

> **Application Android** ajoutant des tuiles rapides pour le DNS privé et le débogage USB.

## Le problème
Changer de DNS privé ou activer le débogage USB oblige à fouiller les réglages Android. On oublie aussi de désactiver le débogage après usage.

## Ce que ça fait vraiment
Deux tuiles font défiler des états choisis, dont des DNS prédéfinis ou personnalisés, avec retour automatique après un délai. Le DNS peut basculer selon le VPN ou le type de réseau. Des raccourcis d'application servent à Tasker ou aux routines Samsung.

## Comment c'est branché
```mermaid
flowchart TD
  toml["gradle/libs.versions.toml"] --> racine["build.gradle.kts"]
  racine --> app["app/build.gradle.kts"]
  app --> src["app/src : tuiles et UI Compose"]
  lic["app/license-config"] --> src
  src --> store["fastlane/metadata"]
```

## Essayer
```bash
adb shell pm grant com.rbn.qtsettings android.permission.WRITE_SECURE_SETTINGS
git clone https://github.com/RBN-Apps/Quick-Tile-Settings.git
```

## Coût et pièges
Android 9 minimum. La permission `WRITE_SECURE_SETTINGS` doit être accordée par ADB, Shizuku ou root, sinon les tuiles ne fonctionnent pas.

## Ce que ce n'est pas
Ce n'est ni un VPN ni un bloqueur de publicités : l'application bascule des réglages système, le filtrage vient du DNS choisi.

## Alternatives
Aucune comparée dans le README, qui cite seulement l'application Private DNS Quick Tile de Joshua Wolfsohn comme inspiration.

## Pour toi
À ignorer pour ton travail data : utilitaire personnel pour téléphone, à garder seulement si tu actives souvent ADB.

