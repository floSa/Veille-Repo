# kivitendo/kivitendo-erp

> **Web ERP** in Perl for the German market: items, customers, quotes, invoices, accounting preparation.

## The problem
A small German business has to manage stock, quotes and invoices while preparing its bookkeeping.

## What it actually does
Manages items, customers, suppliers, stock, offers, invoices, debt collection and basic CRM.
Requests go through CGI or FastCGI to the controllers and the legacy scripts.
The models access the database, whose schema evolves through migration scripts, with DATEV charts of accounts.

## How it is wired
```mermaid
flowchart TD
  CGI["cgi/dispatcher.pl"] --> CTRL["SL/Controller"]
  BIN["bin/mozilla"] --> SLM["SL/AM.pm AR.pm"]
  CTRL --> DB["SL/DB"]
  SLM --> DB
  CTRL --> PRES["SL/Presenter"]
  PRES --> TPL["templates/design40_webpages"]
  DB --> SQL["sql/Pg-upgrade2"]
```

## Trying it
No documented command. The README points to an installation guide in German and to an ansible playbook for Ubuntu.

## Cost and gotchas
Free, with a Perl stack and a PostgreSQL database to administer. Installation documentation in German only. No license declared in the catalogue.

## What it is not
It is not a full ERP for large enterprises, nor software suited to French accounting.
The English interface exists but the product remains designed for Germany.

## Alternatives
No alternative named in the README.

## For you
Skip it: a business ERP in Perl for the German market, with no data or AI contribution.
