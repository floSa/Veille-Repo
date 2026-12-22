---
schema: 1
depot: evan361425/flutter-pos-system
source_readme_sha: c409f39f4cd42242
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# evan361425/flutter-pos-system

> **Caisse enregistreuse** Flutter hors ligne pour petits restaurants et commerces.

## Le problème
Les petits commerces ont besoin de gérer commandes et stock sans abonnement ni connexion permanente.

## Ce que ça fait vraiment
Gère menu, commandes, stock d'ingrédients, caisse et informations clients.
Produit des graphiques personnalisés et imprime des reçus en Bluetooth.
Les données restent sur l'appareil, avec export et sauvegarde vers CSV, Excel ou Google Sheets.

## Comment c'est branché
```mermaid
flowchart TD
  ORD["order_page.dart"] --> REP["repository/cart.dart"]
  REP --> OBJ["order_object.dart"]
  OBJ --> DB["database.dart"]
  ORD --> PRT["printer.dart"]
  PRT --> BT["bluetooth.dart"]
  TRN["transit_page.dart"] --> ST["storage.dart"]
  ANA["analysis_view.dart"] --> OBJ
```

## Essayer
Aucune commande dans le README. L'application se télécharge sur Google Play.

## Coût et pièges
Gratuit, Apache-2.0. La version iOS est annoncée mais absente. Une imprimante Bluetooth compatible est nécessaire pour les reçus.

## Ce que ce n'est pas
Pas un système multi-postes synchronisé ni une solution de paiement par carte. Aucune conformité fiscale n'est documentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : application métier sans apport data ou IA, sauf comme exemple Flutter pour débutant.

