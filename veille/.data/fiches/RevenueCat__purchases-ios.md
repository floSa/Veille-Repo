---
schema: 1
depot: RevenueCat/purchases-ios
source_readme_sha: e63df917729f3bca
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# RevenueCat/purchases-ios

> **SDK Swift** pour gérer achats intégrés et abonnements Apple via le service RevenueCat.

## Le problème
Valider les reçus côté serveur et suivre l'état des abonnements avec StoreKit est pénible.
Il faut aussi des métriques de churn et de revenus récurrents.

## Ce que ça fait vraiment
Enveloppe StoreKit et dialogue avec le backend RevenueCat pour produits, achats et droits.
RevenueCatUI fournit des paywalls et un centre client.
Le service apporte validation des reçus, webhooks, analyses et intégrations.
Compatible Swift et Objective-C.

## Comment c'est branché
```mermaid
flowchart TD
  U1["RevenueCatUI/Templates"] --> S3["Sources/Paywalls"]
  U2["RevenueCatUI/CustomerCenter"] --> S1["Sources/Purchasing"]
  S3 --> S2["Sources/Networking"]
  S1 --> S2
  S1 --> S4["Sources/Logging"]
  T3["Examples/MagicWeather"] --> S1
```

## Essayer
```bash
# Aucune commande documentée. Installation via SPM, miroir conseillé :
# https://github.com/RevenueCat/purchases-ios-spm
```

## Coût et pièges
SDK MIT, mais un compte RevenueCat est requis ; inscription gratuite pour commencer, tarifs non détaillés dans le README.
Xcode 15 minimum, iOS 13 et macOS 10.15 et plus.

## Ce que ce n'est pas
Pas un remplaçant de l'App Store : il s'appuie sur StoreKit.
Pas autonome : la logique serveur reste chez RevenueCat.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer pour un profil data / IA / MLOps : utile seulement si tu monétises une application Apple.

