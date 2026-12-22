---
schema: 1
depot: RevenueCat/purchases-kmp
source_readme_sha: 18e178184ff732e1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# RevenueCat/purchases-kmp

> **SDK Kotlin Multiplatform pour achats intégrés et abonnements via le service RevenueCat.**

## Le problème
StoreKit et Google Play Billing diffèrent, et valider les reçus côté serveur demande une infrastructure.

## Ce que ça fait vraiment
Offre une API commune sur Android, iOS et watchOS au-dessus des SDK natifs, avec suivi du statut d'abonnement. La validation des reçus et les analyses sont faites par le serveur RevenueCat. Les paywalls sont réservés à iOS d'après les prérequis.

## Comment c'est branché
```mermaid
flowchart TD
  UI["revenuecatui Paywall.kt"] --> CORE["core Purchases.kt"]
  CORE --> MOD["models"]
  CORE --> AND["Purchases.android.kt"]
  CORE --> APL["Purchases.apple.kt"]
  AND --> MAPA["mappings androidMain"]
  APL --> MAPI["mappings appleMain"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide de démarrage rapide.

## Coût et pièges
Compte RevenueCat et produits configurés sur les boutiques. Java 8+, Kotlin 2.3.20+, Android 6 et iOS 13 minimum.

## Ce que ce n'est pas
Ce n'est pas un serveur de paiement autonome : le SDK est ouvert, le service est hébergé.

## Alternatives
Aucune nommée : KobanKat est son ancien nom.

## Pour toi
Ignorer, sauf application mobile à abonnement, car cela ne touche ni données d'analyse ni modèles.

