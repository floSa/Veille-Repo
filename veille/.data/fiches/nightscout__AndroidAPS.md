---
schema: 1
depot: nightscout/AndroidAPS
source_readme_sha: f4b4a0d0e2b63c22
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# nightscout/AndroidAPS

> **Une application Android de délivrance automatisée d'insuline, pour personnes diabétiques équipées.**

## Le problème
Ajuster l'insuline en continu selon la glycémie est une charge permanente pour le patient.

## Ce que ça fait vraiment
Reçoit glycémie et état du traitement, calcule une recommandation et commande une pompe.
Affiche état, historique et alarmes, y compris sur montre.
Plusieurs pompes sont intégrées et Nightscout est pris en charge.

## Comment c'est branché
Schéma prudent : la boucle centrale n'a pas été inspectée.
```mermaid
flowchart TD
  U["MainActivity.kt"] --> H["HistoryBrowseActivity.kt"]
  RS["DanaRSService.kt"] --> BUS["RxBus.kt"]
  MT["MedtrumService.kt"] --> BUS
  IA["InsightAlertService.kt"] --> IC["InsightConnectionService.kt"]
  IC --> PUMP["pompe à insuline"]
```

## Essayer
Aucune commande documentée. Le README renvoie vers https://wiki.aaps.app.

## Coût et pièges
Gratuit, mais capteur et pompe compatibles sont nécessaires.
Un formulaire est demandé après trois jours d'usage ; les contributions générées par IA sont refusées.

## Ce que ce n'est pas
Ce n'est pas un dispositif médical vendu clé en main ; le README ne documente pas de certification.
Une erreur d'installation a des conséquences sur la santé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf besoin médical personnel encadré, car ce n'est ni un jeu de données ni un terrain d'expérimentation.

