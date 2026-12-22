---
schema: 1
depot: RevenueCat/purchases-flutter
source_readme_sha: c12b0b5b31616c75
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

# RevenueCat/purchases-flutter

> **Plugin Flutter** qui gère achats intégrés et abonnements via le service RevenueCat.

## Le problème
Intégrer StoreKit et Google Play Billing, puis valider les reçus, demande deux implémentations et un serveur.
Suivre l'état d'un abonnement entre iOS et Android est source d'erreurs.

## Ce que ça fait vraiment
Il enveloppe StoreKit, Google Play Billing et le backend RevenueCat derrière une API Dart.
La validation des reçus se fait côté serveur, avec webhooks et suivi du statut d'abonnement.
Des métriques (conversion, MRR, churn) et des intégrations sont annoncées côté service.
Des paquets satellites ajoutent des écrans d'interface et AdMob.

## Comment c'est branché
```mermaid
flowchart TD
  UI["purchases_ui_flutter"] --> LIB["lib/purchases_flutter.dart"]
  ADM["purchases_admob_flutter"] --> LIB
  LIB --> MOD["lib/models"]
  LIB --> AND["android"]
  LIB --> IOS["ios/purchases_flutter"]
  LIB --> WEB["lib/web"]
```

## Essayer
Aucune commande documentée : il faut ajouter `purchases_flutter` aux dépendances du fichier `pubspec.yaml`.

## Coût et pièges
Le code est MIT, mais il dépend du backend RevenueCat et d'un compte ; le tarif n'est pas détaillé dans le README.
Xcode 14+, Kotlin 2.1+, iOS 13+ et Android 5+ sont exigés.

## Ce que ce n'est pas
Ce n'est pas un moteur de paiement autonome : sans le service, le SDK perd son intérêt.
Ce n'est pas non plus un remplacement des boutiques Apple et Google.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data ou MLOps : c'est un outil de monétisation mobile, sans lien avec tes pipelines.

