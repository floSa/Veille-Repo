---
schema: 1
depot: cashapp/paparazzi
source_readme_sha: 888a3462790536f5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# cashapp/paparazzi

> **Bibliothèque Android** de tests par capture d'écran, sans appareil ni émulateur.

## Le problème
Vérifier l'apparence d'écrans Android exige un appareil ou un émulateur, lents et instables en CI.
Les régressions visuelles passent inaperçues.

## Ce que ça fait vraiment
Elle rend des vues ou des composables dans un test JUnit 4 ou 5.
Un plugin Gradle enregistre des images de référence puis les compare, avec un rapport HTML et les différences.
Git LFS est recommandé pour stocker les images.

## Comment c'est branché
```mermaid
flowchart TD
  G["paparazzi-gradle-plugin"] --> P["paparazzi/src"]
  J["paparazzi-junit-jupiter"] --> P
  V["paparazzi-junit-vintage"] --> P
  S["sample/src"] --> G
  PR["paparazzi-preview-processor"] --> A["paparazzi-annotations"]
```

## Essayer
```bash
./gradlew :sample:testDebug
./gradlew :sample:recordPaparazziDebug
./gradlew :sample:verifyPaparazziDebug
```

## Coût et pièges
Il faut un projet Android avec Gradle.
Lottie et `LocalInspectionMode` demandent des contournements ; la version citée est une alpha 2.0.0.

## Ce que ce n'est pas
Ce n'est pas un test d'interaction sur appareil réel.
Le rendu hors appareil peut différer du comportement matériel.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil de développement Android, sans usage en data science ou MLOps.

