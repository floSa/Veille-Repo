# Crinsane/LaravelShoppingcart

> **Shopping cart for Laravel applications**, for PHP developers of online stores.

## The problem
Managing a cart's lines, quantities, taxes and totals gets rewritten for every store.

## What it actually does
Adds, edits and removes items identified by a `rowId`, computes subtotal, tax and total.
Handles several instances (cart, wishlist), association with a model, database persistence and events.

## How it is wired
```mermaid
flowchart TD
  SP["ShoppingcartServiceProvider.php"] --> CT["Cart.php"]
  FA["Facades/Cart.php"] --> CT
  CT --> CI["CartItem.php"]
  CT --> BU["Contracts/Buyable.php"]
  SP --> CF["config/cart.php"]
  SP --> MG["migration shoppingcart"]
```

## Trying it
```bash
composer require gloudemans/shoppingcart
```

## Cost and gotchas
PHP and Laravel required. Last push in March 2024, 239 open tickets: compatibility with recent Laravel versions is not documented.

## What it is not
Not a store: no payment, catalog or orders.

## Alternatives
None named in the README.

## For you
Skip it: a PHP e-commerce library, unrelated to data or AI and poorly maintained.
