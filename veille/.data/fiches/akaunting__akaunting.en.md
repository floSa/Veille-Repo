# akaunting/akaunting

> **Self-hostable online accounting**, for small businesses and freelancers.

## The problem
Tracking invoices, purchases and banking without dedicated software quickly gets confusing.

## What it actually does
A Laravel and VueJS application: customers, invoices, payment collection via a customer portal or payment module, purchases, banking, reports, imports and exports.
REST API and modules installable from an app store.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> IDX["index.php"]
  IDX --> KER["Kernel.php"]
  KER --> SALES["Controllers/Sales"]
  KER --> PORTAL["Controllers/Portal"]
  PORTAL --> PAY["PaymentController.php"]
  SALES --> DB["Base de donnees"]
```

## Trying it
```bash
git clone https://github.com/akaunting/akaunting.git
composer install ; npm install ; npm run dev
php artisan install --db-name="akaunting" --db-username="root" --db-password="pass" --admin-email="admin@company.com" --admin-password="123456"
```

## Cost and gotchas
PHP 8.1+ and Node 18 or 20 (not 21+). The web root must be the project's, not `public`.
Change the example password.

## What it is not
The extension store is part of the business model: not everything is necessarily free.
The licence is not identified by GitHub.

## Alternatives
No alternative named in the README.

## For you
Skip unless you need to keep your own accounts: nothing for data or MLOps.
