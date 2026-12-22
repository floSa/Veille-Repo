---
schema: 1
depot: Crinsane/LaravelShoppingcart
source_readme_sha: add06c9c2dcbb605
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Crinsane/LaravelShoppingcart

> **Panier d'achat pour applications Laravel**, destiné aux développeurs PHP de boutiques en ligne.

## Le problème
Gérer lignes, quantités, taxes et totaux d'un panier se réécrit à chaque boutique.

## Ce que ça fait vraiment
Ajoute, modifie et retire des articles identifiés par un `rowId`, calcule sous-total, taxe et total.
Gère plusieurs instances (panier, liste d'envies), l'association à un modèle, la sauvegarde en base et des événements.

## Comment c'est branché
```mermaid
flowchart TD
  SP["ShoppingcartServiceProvider.php"] --> CT["Cart.php"]
  FA["Facades/Cart.php"] --> CT
  CT --> CI["CartItem.php"]
  CT --> BU["Contracts/Buyable.php"]
  SP --> CF["config/cart.php"]
  SP --> MG["migration shoppingcart"]
```

## Essayer
```bash
composer require gloudemans/shoppingcart
```

## Coût et pièges
PHP et Laravel requis. Dernier push en mars 2024, 239 tickets ouverts : la compatibilité avec les Laravel récents n'est pas documentée.

## Ce que ce n'est pas
Pas une boutique : ni paiement, ni catalogue, ni commandes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : bibliothèque PHP de commerce en ligne, sans lien avec la donnée ou l'IA et peu maintenue.

