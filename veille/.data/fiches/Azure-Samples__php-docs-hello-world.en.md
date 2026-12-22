# Azure-Samples/php-docs-hello-world

> **Minimal example** of a PHP Hello World page for getting started with Azure App Service.

## The problem
You need a throwaway project to check that a first deployment works.

## What it actually does
An `index.php` file returns a Hello World page.
Azure App Service runs it on every request.

## How it is wired
```mermaid
flowchart TD
  HTTP["Requête HTTP"] --> ASV["Azure App Service"]
  ASV --> SRV["Interpréteur PHP"]
  SRV --> IDX["index.php"]
  README["README.md"] --> ASV
```

## Trying it
No command documented in the README.

## Cost and gotchas
An Azure account is needed; billing depends on the App Service plan chosen.
PHP is required on the service side.

## What it is not
Not an application template: no tests, no structure, no security.
The last push dates from 2024.

## Alternatives
Not documented.

## For you
Skip: a PHP demo of no interest to a data or MLOps profile.
