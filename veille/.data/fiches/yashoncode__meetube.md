---
schema: 1
depot: yashoncode/meetube
source_readme_sha: c94ef97aa8605efc
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# yashoncode/meetube

> Client Android non officiel pour YouTube et YouTube Music, sans publicité, avec téléchargements et paroles synchronisées.

## Le problème
L'application YouTube officielle impose publicités, limites de lecture en arrière-plan et téléchargements restreints.

## Ce que ça fait vraiment
Client Android (APK) pour vidéos et musique : SponsorBlock, Return YouTube Dislike, téléchargements jusqu'en 4K, lecture en arrière-plan, égaliseur, Android Auto, version TV séparée. Option « Ask about any video » avec ta propre clé Gemini.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    A["App Android"] --> B["MediaServiceCore"]
    A --> C["SharedModules"]
    B --> Y["Services YouTube"]
    A --> S["SponsorBlock"]
    A --> G["Gemini clé perso"]
```

## Essayer
```
./gradlew :mobile:assembleStmobileDebug
./gradlew :mobile:assembleStmobileRelease
```

## Coût et pièges
Gratuit. Installation par APK hors Play Store. Dépend de l'API non officielle de YouTube, qui peut casser et enfreint les conditions du service. Sous-modules à cloner (`--recurse-submodules`).

## Ce que ce n'est pas
Pas affilié à YouTube ni Google. Les fonctions IA et paroles passent par des services tiers.

## Alternatives
SmartTube et NewTube sont cités comme les projets dont il s'inspire.

## Pour toi
À ignorer : client de divertissement sans rapport avec data, IA ou MLOps.

