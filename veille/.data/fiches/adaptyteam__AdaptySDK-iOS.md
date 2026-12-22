---
schema: 1
depot: adaptyteam/AdaptySDK-iOS
source_readme_sha: f67028b2937ed45e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: SaaS
prerequis: [compte à créer, clé d'API]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# adaptyteam/AdaptySDK-iOS

> **SDK iOS d'abonnements intégrés et de paywalls, relié au service Adapty.**

## Le problème
Valider les reçus et suivre les abonnements demande un serveur et beaucoup de cas limites.
Modifier un paywall impose sinon une nouvelle version.

## Ce que ça fait vraiment
Encapsule StoreKit et l'API Adapty : achats, accès, validation côté serveur.
Affiche nativement des parcours créés dans un éditeur sans code, avec tests A/B et analyses.
Un pont sert aux frameworks multiplateformes.

## Comment c'est branché
```mermaid
flowchart TD
  ADP["Adapty+Activate"] --> STK["StoreKit"]
  ADP --> BCK["Backend"]
  ADP --> PLC["Placements"]
  PLC --> UIB["UIBuilder"]
  UIB --> AUI["AdaptyUI"]
  AUI --> PLG["AdaptyPlugin"]
```

## Essayer
Aucune commande documentée ; usage dans le code :
```swift
Adapty.activate("YOUR_APP_KEY")
```

## Coût et pièges
Compte Adapty et clé d'application requis ; tarifs non détaillés dans le README.
Les données d'achat des clients transitent par leur service.

## Ce que ce n'est pas
Pas une solution autonome : le code est libre, le service ne l'est pas.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : monétisation d'applications iOS, hors de ton profil data.

