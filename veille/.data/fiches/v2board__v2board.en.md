# v2board/v2board

> Laravel **web panel** for managing subscriptions, with payments and users.

## The problem
Selling and tracking subscriptions to a service requires accounts, coupons and payments.

## What it actually does
A Laravel application with controllers, services and models.
Payment gateways in `app/Payments`, including Alipay.
Scheduled tasks, an administration interface and an SQL schema.
The README details no feature.

## How it is wired
```mermaid
flowchart TD
  IDX["public/index.php"] --> BOOT["bootstrap/app.php"]
  BOOT --> ROUTE["routes/web.php"]
  ROUTE --> HTTP["app/Http"]
  HTTP --> SERV["app/Services"]
  SERV --> MOD["app/Models"]
  SERV --> PAY["app/Payments"]
  MOD --> SQL["database/install.sql"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need PHP 7.3 or later, Composer, MySQL 5.5 or later and Redis. Last push in March 2024, and PHP 7.3 is no longer maintained.

## What it is not
It is neither a turnkey service nor a documented solution. The README does not say what service the subscriptions are for.

## Alternatives
No alternative named in the README.

## For you
Skip: old code, poorly documented and unrelated to data or AI.
