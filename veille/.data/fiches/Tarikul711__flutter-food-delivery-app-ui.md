---
schema: 1
depot: Tarikul711/flutter-food-delivery-app-ui
source_readme_sha: 291ed96b172f56fa
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# Tarikul711/flutter-food-delivery-app-ui

> **Une maquette Flutter d'application de livraison de repas, sans serveur.**

## Le problème
Démarrer une interface de commande de repas depuis une page blanche.

## Ce que ça fait vraiment
Écrans de connexion, accueil, détail d'un plat et commande.
Widgets de menus et transitions animées.
Aucun backend. Annoncée inachevée.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> S["SignInPage.dart"]
  M --> H["HomePage.dart"]
  H --> B["BestFoodWidget.dart"]
  H --> N["BottomNavBarWidget.dart"]
  H --> D["FoodDetailsPage.dart"]
  D --> O["FoodOrderPage.dart"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
SDK Flutter requis. Sans licence déclarée, la réutilisation du code n'est pas autorisée par défaut.

## Ce que ce n'est pas
Ce n'est pas une application de livraison fonctionnelle : ni paiement ni données réelles.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : maquette inachevée, sans licence et sans rapport avec tes sujets.

