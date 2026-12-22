# aureuserp/aureuserp

> **Modular ERP** on Laravel and Filament for SMEs: accounting, inventory, HR, projects.

## The problem
Managing accounting, inventory and HR in separate tools scatters a company's data.

## What it actually does
Provides admin and customer panels, with roles and permissions via Filament Shield.
The modules (sales, purchases, manufacturing, recruitment, etc.) are installed à la carte through an Artisan command.
An API, seen on storage categories, validates, authorises and persists via Eloquent.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> ADM["AdminPanelProvider.php"]
  ADM --> UI["StorageCategoryResource.php"]
  API["StorageCategoryController.php"] --> REQ["StorageCategoryRequest.php"]
  API --> POL["StorageCategoryPolicy.php"]
  API --> MOD["StorageCategory.php"]
  MOD --> DB["Base de données"]
```

## Trying it
```bash
git clone https://github.com/aureuserp/aureuserp.git
composer install
php artisan erp:install
php artisan serve
```

## Cost and gotchas
PHP 8.3+, Composer, MySQL, MariaDB or PostgreSQL. Uninstalling a module deletes its tables and data.
A managed hosting offer is proposed by the publisher.

## What it is not
Not a turnkey product with no administration.
The README's "production-proven" claim is not backed by any figure.

## Alternatives
No alternative named in the README.

## For you
Skip, since a PHP ERP does not serve data, AI or MLOps work.
