---
schema: 1
depot: recloudstream/extensions
source_readme_sha: e0fe2119c94ea293
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# recloudstream/extensions

> **Collection d'extensions** pour l'application Android de lecture vidéo Cloudstream.

## Le problème
L'application a besoin de fournisseurs pour accéder à des sources de vidéos.

## Ce que ça fait vraiment
Regroupe des modules Gradle en Kotlin, chacun avec un plugin et un fournisseur.
Couvre notamment Twitch, YouTube, Dailymotion, Internet Archive et Invidious.
Publie un `repo.json` qui sert de catalogue d'installation.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> BG["build.gradle.kts"]
  BG --> TP["TwitchPlugin.kt"]
  TP --> TV["TwitchProvider.kt"]
  BG --> YP["YoutubePlugin.kt"]
  RJ["repo.json"] --> BG
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Nécessite l'application Cloudstream. Les conditions d'usage des sites sources s'appliquent.
Aucune licence déclarée.

## Ce que ce n'est pas
Pas une application autonome.
Pas un hébergeur de contenus.

## Alternatives
- Aliucord : cité comme base du système de plugins, pour un tout autre usage (Discord mobile).

## Pour toi
Ignorer : extensions de lecteur vidéo, sans usage en data ou MLOps.

