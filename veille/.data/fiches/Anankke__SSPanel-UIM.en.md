# Anankke/SSPanel-UIM

> **A PHP panel to manage a commercial proxy service**, with users, nodes and billing.

## The problem
Selling proxy access to several users requires accounts, quotas, payments and traffic tracking.

## What it actually does
Manages users, Shadowsocks, V2Ray, Trojan or TUIC nodes, and subscriptions.
Alipay, PayPal, Stripe, Cryptomus payments; mail notifications and bots.
LLM-assisted ticket replies.

## How it is wired
```mermaid
flowchart TD
  IDX["public/index.php"] --> R["app/routes.php"]
  R --> MID["Middleware"]
  MID --> CTRL["Controllers"]
  CTRL --> SERV["Services/Subscribe.php"]
  CTRL --> PAY["Gateway/Stripe.php"]
  CTRL --> MOD["Models/User.php"]
```

## Trying it
No command documented in the README, which points to the online documentation.

## Cost and gotchas
Debian 11+, Nginx over HTTPS, PHP 8.2+, MariaDB or MySQL (strict mode disabled), Redis 7.
LLM keys and payment gateways are at your expense.

## What it is not
It is not a proxy server: the nodes are separate.
Selling this kind of access is regulated, or even forbidden, depending on the country.

## Alternatives
No alternative named in the README.

## For you
Skip it: a tool for operating a proxy service, outside the data field and legally risky.
