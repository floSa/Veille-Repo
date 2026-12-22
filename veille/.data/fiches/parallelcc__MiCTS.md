---
schema: 1
depot: parallelcc/MiCTS
source_readme_sha: d0ccc0614a86b497
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# parallelcc/MiCTS

> **Application Android** qui déclenche Circle to Search de Google sur Android 9 à 16.

## Le problème
Certains appareils n'offrent pas le déclenchement de Circle to Search.

## Ce que ça fait vraiment
Ouvrir l'application ou toucher une tuile lance la recherche. Avec root et LSPosed, un module ajoute des déclencheurs (barre de gestes, Home) et fait passer l'appareil pour un autre modèle auprès de Google.

## Comment c'est branché
```mermaid
flowchart TD
  V["libs.versions.toml"] --> A["app/build.gradle.kts"]
  A --> S["app/src"]
  A --> P["proguard-rules.pro"]
  C["crowdin.yml"] --> S
  S --> G["application Google"]
```

## Essayer
Aucune commande documentée ; le README décrit l'installation de l'APK et les réglages.

## Coût et pièges
Gratuit. Google à jour et assistant par défaut requis ; les options avancées demandent root et LSPosed.

## Ce que ce n'est pas
Ce n'est pas une réimplémentation de la fonction : elle ne fait que la déclencher et ne corrige pas ses problèmes.

## Alternatives
Non documenté : aucune alternative nommée.

## Pour toi
À ignorer, car c'est une retouche d'usage sur téléphone sans lien avec la data.

