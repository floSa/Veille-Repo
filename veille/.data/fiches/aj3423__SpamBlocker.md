---
schema: 1
depot: aj3423/SpamBlocker
source_readme_sha: 2b15878fb35638ff
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# aj3423/SpamBlocker

> **Bloqueur d'appels** et de SMS indésirables pour Android 10 et plus.

## Le problème
Les démarchages et les rafales de SMS interrompent sans cesse, et les filtres d'origine sont peu réglables.

## Ce que ça fait vraiment
Agit comme application d'identification d'appelant et reprend les notifications SMS. Combine contacts, expressions régulières, attestation STIR/SHAKEN, bases de spam téléchargeables, horaires et interrogation d'API, plus un filtre SMS entraîné localement. Fonctionne sans rester en arrière-plan.

## Comment c'est branché
```mermaid
flowchart TD
  A["build.gradle.kts"] --> B["app/build.gradle.kts"]
  C["libs.versions.toml"] --> A
  B --> D["app/src"]
  B --> E["proguard-rules.pro"]
  F["metadata/en-US"] --> D
```

## Essayer
```bash
apksigner verify --print-certs SpamBlocker.apk
```
L'installation se fait par l'APK ; aucune autre commande documentée.

## Coût et pièges
Gratuit. Il faut désactiver les notifications de l'application SMS pour éviter les doublons. Les permissions sont facultatives mais nombreuses, et les fonctions en ligne exposent ton IP et le numéro signalé.

## Ce que ce n'est pas
Pas une messagerie : elle n'envoie ni n'affiche l'historique complet. Ni RCS ni Android 9 ou antérieur. Des copies non officielles circulent sur le Play Store.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utilitaire de téléphone, dont le filtre « IA locale » n'est pas décrit assez pour servir d'exemple technique.

