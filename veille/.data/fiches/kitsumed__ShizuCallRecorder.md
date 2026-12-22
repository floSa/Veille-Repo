---
schema: 1
depot: kitsumed/ShizuCallRecorder
source_readme_sha: 3b4392ad5bdfd4d9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# kitsumed/ShizuCallRecorder

> **Enregistreur d'appels** Android sans root, via Shizuku, pour téléphones récents.

## Le problème
Android bloque l'enregistrement des appels par les applications ordinaires, ce qui pousse sinon à rooter son téléphone.

## Ce que ça fait vraiment
Utilise Shizuku pour obtenir les permissions du shell ADB et appelle des API Android cachées. Enregistre les deux côtés d'un appel en stéréo, en Opus ou AAC, avec enregistrement automatique et règles d'exclusion. La VoIP n'est prise en charge qu'au mieux, à partir d'Android 14.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/build.gradle.kts"] --> B["app/src"]
  C["android-framework-hidden-stubs"] --> B
  D["libs.versions.toml"] --> A
  E["aboutLibrariesConfig"] --> B
  F["docs/troubleshooting"]
  G["docs SUPPORT"] --> F
```

## Essayer
Aucune commande documentée. L'APK se télécharge (F-Droid ou releases), puis la configuration suit la documentation SUPPORT.

## Coût et pièges
Shizuku à installer et configurer. Android 11 reste limité (écran déverrouillé). Les API cachées peuvent casser à chaque version ou surcouche constructeur, et le filtrage des contacts peut échouer.

## Ce que ce n'est pas
Ni un outil légalement neutre ni fiable de façon déterministe : le consentement des interlocuteurs reste à ta charge, et l'application ne les prévient pas.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : utilitaire personnel Android, avec un risque juridique et aucun lien avec la data.

