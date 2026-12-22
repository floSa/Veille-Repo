# evan361425/flutter-pos-system

> **Offline Flutter point-of-sale** for small restaurants and shops.

## The problem
Small businesses need to manage orders and stock without a subscription or a permanent connection.

## What it actually does
Manages menu, orders, ingredient stock, cash register and customer information.
Produces custom charts and prints receipts over Bluetooth.
Data stays on the device, with export and backup to CSV, Excel or Google Sheets.

## How it is wired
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

## Trying it
No command in the README. The app is downloaded from Google Play.

## Cost and gotchas
Free, Apache-2.0. The iOS version is announced but absent. A compatible Bluetooth printer is needed for receipts.

## What it is not
Not a synchronised multi-station system nor a card payment solution. No tax compliance is documented.

## Alternatives
None named in the README.

## For you
Skip: a business app with no data or AI contribution, except as a Flutter example for beginners.
