---
schema: 1
depot: CellularPrivacy/Android-IMSI-Catcher-Detector
source_readme_sha: 89a60fc2aef8c810
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# CellularPrivacy/Android-IMSI-Catcher-Detector

> **Application Android** tentant de détecter les fausses antennes IMSI-catchers, pour personnes exposées.

## Le problème
Une fausse antenne peut localiser ou intercepter un téléphone sans laisser de trace visible.

## Ce que ça fait vraiment
Vérifie la cohérence des antennes, des identifiants LAC/Cell et des cellules voisines.
Surveille la force du signal, détecte les SMS silencieux et les femtocellules.
Un service stocke les mesures avec Realm et les montre sur une carte.

## Comment c'est branché
```mermaid
flowchart TD
  main["MainActivity.java"] --> svc["AimsicdService.java"]
  svc --> cell["CellTracker.java"]
  svc --> sig["SignalStrengthTracker.java"]
  cell --> ril["RilExecutor.java"]
  cell --> data["DefaultDataTransaction.java"]
  data --> realm["RealmHelper.java"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, GPL-3.0. Le README annonce une reprise à venir avec une version allégée : l'état actuel est incertain.

## Ce que ce n'est pas
Ne protège ni les appels, ni les données, ni les SMS, et ne chiffre rien.
La détection est heuristique : une alerte ou son absence ne prouve rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : sujet de vie privée mobile, projet en attente de reprise, rien à réutiliser pour un profil IA.

