---
schema: 1
depot: stripe/stripe-ios
source_readme_sha: 89b4c92594c8b4df
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS, télémétrie]
verdict: ignorer
---

# stripe/stripe-ios

> **SDK iOS de paiement** Stripe, pour intégrer cartes, Apple Pay et vérification d'identité.

## Le problème
Collecter des numéros de carte soi-même impose la conformité PCI et l'authentification forte.

## Ce que ça fait vraiment
Écrans prêts à l'emploi (PaymentSheet) et API bas niveau.
Les données sensibles partent directement chez Stripe.
3D Secure natif, scan de carte, modules Identity et Connect.

## Comment c'est branché
```mermaid
flowchart TD
  C["StripeCore"] --> P["StripePayments"]
  C --> U["StripeUICore"]
  U --> PU["StripePaymentsUI"]
  P --> PU
  PU --> S["StripePaymentSheet"]
  D["Stripe3DS2"] --> P
```

## Essayer
```bash
bundle install && bundle exec fastlane stripeios_tests
```

## Coût et pièges
Compte Stripe nécessaire ; les frais de transaction s'appliquent (montants non documentés ici).
Le SDK collecte des données de prévention de fraude ; iOS 15+.

## Ce que ce n'est pas
Ce n'est pas utilisable pour les biens numériques consommés dans l'application : Apple impose ses achats intégrés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : brique de paiement mobile, hors de ton champ data et IA.

