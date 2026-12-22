---
schema: 1
depot: Tornaco/Thanox
source_readme_sha: 0159bcf6e4482c9a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# Tornaco/Thanox

> **Gestionnaire système Android activé par Xposed, Magisk ou Shizuku, pour utilisateurs avancés.**

## Le problème
Android laisse peu de contrôle sur le comportement des applications sans outils système.

## Ce que ça fait vraiment
D'après le code, une application s'appuie sur des modules fonctionnels et un module qui s'accroche au framework Android.
Des profils sont fournis dans files/profile.
Android 16 est pris en charge.
Le README ne détaille pas les fonctions.

## Comment c'est branché
```mermaid
flowchart TD
  APP["android/app"] --> MOD["android/modules"]
  MOD --> FW["android/android_framework"]
  MOD --> AP["android/annotation_processors"]
  FW --> TP["android/third_party"]
  PROF["files/profile"] --> APP
  GR["android/build.gradle.kts"] --> APP
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Activation par Xposed (LSP recommandé), Shizuku avec moins de fonctions, ou Magisk qui n'est plus maintenu.
Modifier le système expose à l'instabilité du téléphone.

## Ce que ce n'est pas
Pas une app qui fonctionne pleinement sans accès privilégié. La documentation est externe au README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est de la personnalisation Android sans lien avec la data ou l'IA.

