# TheHostingTool/TheHostingTool

> **PHP client management script** for free web hosts.

## The problem
Managing sign-ups, accounts, invoices and support of a free hosting service by hand quickly takes all your time.

## What it actually does
PHP panel with admin, client, order and support areas. It manages the database, invoices, servers (whm or da modules), account types and PayPal. Rendering goes through templates and themes.

## How it is wired
```mermaid
flowchart TD
  ADM["admin/index.php"] --> MAIN["class_main.php"]
  ORD["order/index.php"] --> MAIN
  MAIN --> DB["class_db.php"]
  MAIN --> INV["class_invoice.php"]
  MAIN --> SRV["class_server.php"]
  SRV --> WHM["servers/whm.php"]
  INV --> PP["paypal.class.php"]
```

## Trying it
No command documented: visit `/install` on the server and follow the wiki guide.

## Cost and gotchas
Free, but PHP code with no push since 2020: check PHP compatibility and security before any exposure. Upgrades are done version by version.

## What it is not
It is not a host nor a complete server panel: it relies on existing servers. The README announces GPLv3, not recognised by GitHub.

## Alternatives
No alternative named in the README.

## For you
Skip: a de facto abandoned project, exposing payments and client accounts, with no link to a data profile.
