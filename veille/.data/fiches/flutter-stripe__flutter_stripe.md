---
schema: 1
depot: flutter-stripe/flutter_stripe
source_readme_sha: 8fd1a3377d200ea2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API, service tiers]
cout: clé d'API à ta charge
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, dépend d'un SaaS]
verdict: ignorer
---

# flutter-stripe/flutter_stripe

> Plugin Flutter pour encaisser via Stripe dans des applications Android, iOS et web.

## Le problème
Intégrer les SDK de paiement natifs et l'authentification forte dans une application Flutter est long et sensible.

## Ce que ça fait vraiment
Il expose Payment Sheet, champs de carte, Apple Pay, Google Pay et 3D Secure, avec une interface commune implémentée pour Android, iOS et web. Les données de carte partent directement chez Stripe. Le support web est annoncé très expérimental et partiel.

## Comment c'est branché
```mermaid
flowchart TD
  LIB["example/lib/main.dart"] --> PI["stripe_platform_interface"]
  LIB --> SRV["example/server"]
  PI --> AND["stripe_android"]
  PI --> IOS["stripe_ios"]
  PI --> WEB["stripe_web"]
  WEB --> JS["stripe_js"]
```

## Essayer
```bash
dart pub add flutter_stripe
flutter build web --wasm
```

## Coût et pièges
Compte et clés Stripe requis, avec serveur pour créer les paiements. Android impose plusieurs réglages (FlutterFragmentActivity, thème AppCompat). Les biens numériques doivent souvent passer par l'achat intégré du magasin.

## Ce que ce n'est pas
Ce n'est pas un backend de paiement. CardField et CardForm sont en voie d'abandon au profit de Payment Sheet.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer en data et MLOps : utile seulement pour encaisser depuis une application Flutter.

