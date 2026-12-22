---
schema: 1
depot: eu-digital-identity-wallet/av-app-android-wallet-ui
source_readme_sha: 6a98a861997aac9a
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# eu-digital-identity-wallet/av-app-android-wallet-ui

> **Application Android de référence pour prouver sa majorité, destinée aux États membres.**

## Le problème
Prouver son âge en ligne sans solution commune oblige chaque pays à tout reconstruire.

## Ce que ça fait vraiment
Obtient, stocke et présente une attestation d'âge à des services en ligne, via OpenID4VCI et OpenID4VP. Dérivée du portefeuille EUDI, découpée en modules Gradle. Un émetteur et un vérificateur de démonstration sont en ligne.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app"] --> ASM["assembly-logic"]
  ASM --> ONB["onboarding-feature"]
  ISS["issuance-feature"] --> BIZ["business-logic"]
  PRES["presentation-feature"] --> BIZ
  BIZ --> STO["storage-logic"]
  BIZ --> NET["network-logic"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide de build.

## Coût et pièges
Android API 29 minimum. La production demande durcissement, stockage sécurisé, gestion des clés et conformité juridique à la charge de l'intégrateur.

## Ce que ce n'est pas
Ce n'est pas une application prête à publier ni un service officiel déployé. La démo est en cours de mise à jour.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est de l'identité numérique mobile, sans lien avec la data ou le MLOps.

