---
schema: 1
depot: jay3-yy/BiliPai
source_readme_sha: 73611b75e4b53354
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS, télémétrie]
verdict: ignorer
---

# jay3-yy/BiliPai

> **Client Android non officiel** de BiliBili en Kotlin et Jetpack Compose.

## Le problème
Qui veut une autre expérience que le client officiel de BiliBili, sur téléphone ou tablette, n'en a pas d'intégrée.

## Ce que ça fait vraiment
Lecture DASH avec danmaku, mode audio, anime et direct, messages, cache hors ligne.
Plugins (saut de segments, suppression de publicités, amélioration d'image), diffusion DLNA et Cast, sauvegarde WebDAV.

## Comment c'est branché
```mermaid
flowchart TD
  main["MainActivity.kt"] --> play["PlaybackService.kt"]
  main --> plug["PluginManager.kt"]
  main --> db["AppDatabase.kt"]
  main --> set["SettingsManager.kt"]
  play --> dan["danmaku-engine"]
  set --> dav["WebDavBackupService.kt"]
```

## Essayer
```bash
git clone https://github.com/jay3-yy/BiliPai.git
cd BiliPai
./gradlew :app:assembleDev
```

## Coût et pièges
Android 8.0 ou plus ; compilation avec JDK 21 et un jeton GitHub Packages. Certaines qualités exigent un compte BiliBili.

## Ce que ce n'est pas
Sans affiliation avec BiliBili, et dépendant de ses API. Des statistiques d'usage sont gérées dans les réglages.
La version télévision est annoncée pour plus tard.

## Alternatives
PiliPlus : cité par le README comme référence de lecture et d'expérience mobile.

## Pour toi
À ignorer : client de divertissement pour une plateforme chinoise, sans lien avec la data ou l'IA.

