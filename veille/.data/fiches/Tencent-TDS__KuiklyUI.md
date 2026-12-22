---
schema: 1
depot: Tencent-TDS/KuiklyUI
source_readme_sha: 33c9be9279cdfd7e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# Tencent-TDS/KuiklyUI

> **Cadre d'interface multiplateforme en Kotlin**, pour les équipes d'applications mobiles.

## Le problème
Maintenir des interfaces séparées pour Android, iOS et HarmonyOS multiplie le travail.

## Ce que ça fait vraiment
Code Kotlin partagé, rendu natif par plateforme, DSL maison ou Compose.
Produit des binaires natifs et des livrables dynamiques.
Web et mini-programmes en bêta, macOS en alpha.

## Comment c'est branché
```mermaid
flowchart TD
  AN["core-annotations"] --> KSP["core-ksp"]
  KSP --> CORE["core"]
  AR["core-render-android"] --> CORE
  CORE --> IR["core-render-ios"]
  DEMO["demo"] --> CORE
  APP["androidApp"] --> AR
```

## Essayer
```bash
./2.0_ohos_demo_build.sh
```
Android : ouvrir le projet dans Android Studio et lancer `androidApp`.

## Coût et pièges
JDK 17, Android Studio, Xcode et CocoaPods, DevEco Studio pour HarmonyOS. Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas le Compose officiel : une copie adaptée de la version 1.7.3, sous un autre nom de paquet.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : développement mobile multiplateforme, sans apport pour la data ou l'IA.

