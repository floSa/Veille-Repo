---
schema: 1
depot: swirldev/swirl_courses
source_readme_sha: 2b558fe9f2610d73
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# swirldev/swirl_courses

> **Cours interactifs de R et de statistiques** à suivre dans la console avec le paquet swirl.

## Le problème
Apprendre R par la lecture seule n'entraîne pas à taper le code.

## Ce que ça fait vraiment
Cours de programmation R, nettoyage de données, régression et inférence statistique.
Chaque leçon combine `lesson.yaml`, `initLesson.R` et `customTests.R`, listés dans un `MANIFEST`.
Un guide aide à écrire ses propres cours.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["MANIFEST"] --> YAML["lesson.yaml"]
  YAML --> TEST["customTests.R"]
  RP["R_Programming"] --> EDA["Exploratory_Data_Analysis"]
  EDA --> SI["Statistical_Inference"]
  SI --> RM["Regression_Models"]
  WSC["Writing_swirl_Courses"] --> YAML
```

## Essayer
```
install.packages("swirl")
library(swirl)
install_course("R Programming")
swirl()
```

## Coût et pièges
Gratuit, mais il faut R. Les noms de cours sont sensibles à la casse.
Aucun push depuis janvier 2024, 210 issues ouvertes.

## Ce que ce n'est pas
Pas un cours de machine learning ; certains modules sont encore en développement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile pour débuter en R ; sans intérêt si tu travailles en Python ou maîtrises déjà les statistiques de base.

