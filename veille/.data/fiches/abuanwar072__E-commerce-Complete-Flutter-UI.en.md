# abuanwar072/E-commerce-Complete-Flutter-UI

> **Flutter e-commerce interface template** for Android and iOS, without a back end.

## The problem
Designing a hundred or so mobile shop screens takes weeks.

## What it actually does
Provides sign-up, product, cart, profile and order screens in light and dark themes. No real data: to be connected to Firebase, WordPress or an API.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> R["router.dart"]
  R --> L["login_screen.dart"]
  R --> E["entry_point.dart"]
  E --> H["home_screen.dart"]
  H --> C["product_card.dart"]
  H --> P["product_details_screen.dart"]
  P --> K["cart_screen.dart"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
No declared licence, so reuse is not allowed by default. The full template is downloaded from FlutterLibrary.com.

## What it is not
Not a working shop: no payment and no server. Some screens are announced but missing.

## Alternatives
No alternative named in the README.

## For you
Skip it: interface only and without a licence, nothing to reuse safely.
