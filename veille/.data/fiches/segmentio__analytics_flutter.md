---
schema: 1
depot: segmentio/analytics_flutter
source_readme_sha: ab774477917cb6db
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: freemium
maturite: expérimental
gouvernance: entreprise
alertes: [dépend d'un SaaS, télémétrie]
verdict: ignorer
---

# segmentio/analytics_flutter

> **SDK Segment pour Flutter**, pour les développeurs mobiles qui envoient des événements analytiques.

## Le problème
Brancher chaque outil d'analyse séparément dans une application mobile multiplie le code.
Un collecteur unique simplifie le routage.

## Ce que ça fait vraiment
Le paquet segment_analytics collecte les événements.
Des plugins les relient à Adjust, AppsFlyer, Firebase et aux identifiants publicitaires (AdvertisingID, IDFA).
Une application d'exemple montre l'intégration.

## Comment c'est branché
```mermaid
flowchart TD
  LB["example/lib main.dart"] --> CO["packages/core"]
  LB --> PL["packages/plugins"]
  PL --> CO
  AND["example/android"] --> LB
  IOS["example/ios"] --> LB
  WEB["example/web"] --> LB
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Compte Segment nécessaire ; bêta soumise aux conditions First Access de Segment. Vérifier le consentement avant de collecter des identifiants.

## Ce que ce n'est pas
Ce n'est pas un outil d'analyse autonome : les données partent vers Segment.
Ce n'est pas une version stable annoncée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si ton organisation utilise déjà Segment avec Flutter : sinon il impose un SaaS pour une bêta.

