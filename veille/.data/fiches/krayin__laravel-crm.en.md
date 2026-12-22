# krayin/laravel-crm

> **Open source CRM** in Laravel and Vue.js for small businesses managing their leads.

## The problem
Tracking leads, contacts and pipelines in spreadsheets loses information.

## What it actually does
Administration of sales pipelines and stages, contacts, products, quotes, activities and campaigns.
Dashboard, custom attributes, email parsing via Sendgrid.
Modular architecture under `packages/Webkul`, with data import.

## How it is wired
```mermaid
flowchart TD
  A["administrateur"] --> C["PipelineController.php"]
  C --> F["PipelineForm.php"]
  C --> R["PipelineRepository.php"]
  R --> M["Pipeline.php"]
  R --> D["config/database.php"]
  I["DataTransfer Importers"] --> D
```

## Trying it
```bash
composer create-project
php artisan krayin-crm:install
php artisan serve
```
The first command is taken verbatim from the README, without a package name.

## Cost and gotchas
PHP 8.3, Composer 2.5, MySQL 8 or MariaDB 11.4, 3 GB of RAM, Apache or NGINX.
Default admin credentials (`admin@example.com` / `admin123`) to change. Cloud hosting and extensions offered separately.

## What it is not
Not a turnkey service without a server: installation is manual.
The multi-tenant SaaS version and the WhatsApp and VoIP extensions are separate offers.

## Alternatives
not documented

## For you
Skip it: a PHP business app unrelated to data or MLOps, except as a source of CRM data.
