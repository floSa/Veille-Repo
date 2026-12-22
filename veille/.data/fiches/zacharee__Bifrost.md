---
schema: 1
depot: zacharee/Bifrost
source_readme_sha: 80662ab1a5c0284c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, télémétrie]
verdict: ignorer
---

# zacharee/Bifrost

> **Téléchargeur graphique** de firmwares Samsung, multiplateforme, pour bricoleurs et réparateurs de téléphones.

## Le problème
Récupérer un firmware Samsung officiel pour une région donnée passe souvent par des sites tiers peu fiables ou des outils limités à Windows.

## Ce que ça fait vraiment
Il télécharge les firmwares depuis les serveurs Samsung, avec choix de la région (CSC).
La logique vient de Samloader, portée de Python vers Kotlin.
Une même interface Compose tourne sous Windows, Linux, macOS, Android et iOS.

## Comment c'est branché
```mermaid
flowchart TD
  BG["build.gradle.kts"] --> CB["common/build.gradle.kts"]
  CB --> CS["common/src"]
  CS --> AND["android/src"]
  CS --> DSK["desktop/src"]
  CS --> IOS["iosApp/iosApp"]
  DSK --> CONV["conveyor.conf"]
```

## Essayer
```bash
brew install --cask bifrost
```
Ou les binaires de la page Releases. En développement : `./gradlew :desktop:run`.

## Coût et pièges
Gratuit. Samsung bride parfois le débit et renvoie des erreurs 400/401. Les rapports d'erreur partent vers Bugsnag. Certains antivirus le signalent à cause d'un homonyme malveillant.

## Ce que ce n'est pas
Pas un outil de flashage : il télécharge. Il ne fournit pas les firmwares complets des montres, que Samsung ne publie pas.

## Alternatives
Aucune alternative proposée ; Samloader n'est cité que comme base du code.

## Pour toi
Utile si tu réinstalles un Samsung, sans rapport avec la data ou l'IA : à garder hors veille métier.

