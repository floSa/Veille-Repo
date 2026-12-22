# crmeb/CRMEB

> **Online commerce system** in PHP, for WeChat, web and mobile shops.

## The problem
Setting up a multi-channel shop with payment and promotions from scratch takes a long time.

## What it actually does
Catalogue, cart, orders, payments and customer accounts.
More than twenty marketing modules, a drag-and-drop page editor, themes.
ThinkPHP 6, ElementUI and UniApp, with an admin API.

## How it is wired
```mermaid
flowchart TD
  SH(("Client")) --> API["app/api"]
  ADM(("Marchand")) --> AAPI["app/adminapi"]
  API --> SRV["app/services"]
  AAPI --> SRV
  SRV --> DAO["app/dao"]
  DAO --> DB[("MySQL")]
```

## Trying it
```bash
docker run -d --name crmeb -p 8080:80 ccr.ccs.tencentyun.com/crmebky_php/crmebky:latest
```

## Cost and gotchas
Actual requirement: PHP 7.1 to 7.4, MySQL, optional Redis. Some themes are paid.
Demo passwords to change; do not open 3306 and 6379 to the world.

## What it is not
Not a hosted service. The stack relies on old PHP versions.

## Alternatives
None named in the README.

## For you
Skip: PHP commerce aimed at the Chinese market, far from data and MLOps.
