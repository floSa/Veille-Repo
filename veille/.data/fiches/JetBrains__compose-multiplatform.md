---
schema: 1
depot: JetBrains/compose-multiplatform
source_readme_sha: 82a132a64235aae2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# JetBrains/compose-multiplatform

> **Framework d'interface déclarative** en Kotlin partagé entre iOS, Android, bureau et web.

## Le problème
Écrire la même interface pour chaque plateforme multiplie le code et les écarts.

## Ce que ça fait vraiment
Reprend l'API de Jetpack Compose sur iOS, Android, bureau (JVM) et web, avec accès aux API natives. Un plugin Gradle configure, génère les ressources et empaquette les applications de bureau et web.

## Comment c'est branché
```mermaid
flowchart TD
  GP["gradle-plugins/compose"] --> RES["Génération de ressources"]
  GP --> DP["Empaquetage bureau"]
  GP --> WB["Empaquetage web"]
  RES --> RL["components/resources"]
  CO["components"] --> RL
  HC["html/core"] --> WB
  EX["examples"] --> RL
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux guides de démarrage par plateforme.

## Coût et pièges
Gratuit sous Apache-2.0. Demande la chaîne Kotlin et Gradle, et les outils natifs de chaque cible. Le web est en bêta.

## Ce que ce n'est pas
Ce n'est pas un moyen d'écrire des interfaces en Python. Compose HTML n'est pas multiplateforme : Kotlin/JS seulement.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car cet écosystème Kotlin d'interfaces mobiles ne sert pas un travail data ou IA.

