---
schema: 1
depot: adaptyteam/AdaptySDK-Flutter
source_readme_sha: a8ec14234def461a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# adaptyteam/AdaptySDK-Flutter

> **SDK Flutter** d'abonnements intégrés, adossé au service Adapty, pour éditeurs d'applications mobiles.

## Le problème
Les achats intégrés demandent validation des reçus, gestion des essais et remboursements côté serveur.

## Ce que ça fait vraiment
Expose une API Dart relayée vers des modules natifs iOS et Android.
Affiche des parcours d'achat créés dans un éditeur sans code.
Permet des tests A/B de prix et de paywalls sans publier de version.
Fournit des analyses d'abonnement dans le service.

## Comment c'est branché
```mermaid
flowchart TD
  EX["example/lib/main.dart"] --> E["lib/adapty_flutter.dart"]
  E --> S["lib/src"]
  S --> AN["android/src"]
  S --> IO["ios/adapty_flutter"]
  T["test"] --> S
```

## Essayer
```bash
flutter config --enable-swift-package-manager
```
Cette commande ne concerne que Flutter 3.32 à 3.43 ; l'installation est décrite dans le guide externe.

## Coût et pièges
Flutter 3.32, iOS 15, Xcode 26 minimum. Le README ne donne pas les tarifs du service.
La logique de validation reste chez Adapty.

## Ce que ce n'est pas
Pas une solution autonome : sans le service, le SDK ne sert à rien.
Le code ouvert ne couvre pas le serveur.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : monétisation mobile, sans lien avec la data ou le MLOps.

