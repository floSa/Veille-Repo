# Blair2004/NexoPOS

> **Web point of sale** with inventory and accounting for shops and restaurants.

## The problem
Sales, stock, customers and purchases scattered across tools complicate running a business.

## What it actually does
Checkout, payments, inventory, purchasing, accounting, roles and reports.
Separate modules sold on a marketplace, including Oxen for AI assistance with MCP access.

## How it is wired
```mermaid
flowchart TD
  TS["resources/ts Vue"] --> RT["routes/"]
  RT --> HTTP["app/Http"]
  HTTP --> SV["app/Services"]
  SV --> MD["app/Models"]
  SV --> EV["app/Events"]
  MD --> MIG["database/migrations"]
```

## Trying it
```bash
composer install
cp .env.example .env
php artisan key:generate
npm install
npm run build
```

## Cost and gotchas
PHP 8.2+, MariaDB or MySQL, Composer, Node 24 and a task queue.
Several features go through marketplace modules.

## What it is not
It is not an all-inclusive core: the modules are not in this repository.

## Alternatives
None cited in the README.

## For you
Skip it, since it is business management in PHP, outside your field.
