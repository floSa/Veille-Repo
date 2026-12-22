# invoiceninja/invoiceninja

> **Laravel invoicing application**, hosted or self-hosted, for freelancers and small businesses.

## The problem
Quotes, invoices, payments and expenses scattered across spreadsheets are hard to track.

## What it actually does
Laravel API and client portal: invoices, quotes, purchase orders, expenses, reports, e-invoicing with Peppol.
The path is middleware, Form Request, controller, repository, service, event then transformer.
Mobile and desktop applications compatible with self-hosting.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> API["HTTP API"]
  API --> CTRL["InvoiceController"]
  CTRL --> SVC["app/Services/Invoice"]
  CTRL --> PDF["HtmlEngine.php"]
  CL["Client"] --> PORTAL["Portail client"]
  PORTAL --> PAY["PaymentController"]
```

## Trying it
```bash
git clone --depth 1 -b v5.11.53 https://github.com/invoiceninja/invoiceninja.git
cp .env.example .env
composer i -o --no-dev
php artisan serve
```

## Cost and gotchas
Losing the `APP_KEY` makes the application unusable. PHP and a database to manage.
Removing the branding on the client side costs a license at 40 dollars a year.

## What it is not
The code is "source-available": read the license before resale or redistribution.
It is not full accounting.

## Alternatives
No alternative named in the README.

## For you
Skip unless you need to invoice as a freelancer: it is a management tool, not a data building block.
