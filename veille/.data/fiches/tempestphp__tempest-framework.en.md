# tempestphp/tempest-framework

> **PHP framework** aiming for minimal configuration, for developers of web and console applications.

## The problem
PHP frameworks impose a lot of their own code and configuration.

## What it actually does
Routes and console commands declared by PHP attributes on methods.
Maps requests to objects and handles migrations and events.
Monorepo where router, database, console, validation and generation are separate packages.

## How it is wired
```mermaid
flowchart TD
  PUB["public/index.php"] --> SRC["src/Tempest"]
  BIN["tempest"] --> CON["packages/console"]
  SRC --> ROUTER["packages/router"]
  SRC --> DB["packages/database"]
  ROUTER --> VAL["packages/validation"]
  DB --> VAL
  CON --> GEN["packages/generation"]
```

## Trying it
```bash
composer create-project tempest/app <name>
composer require tempest/framework
```

## Cost and gotchas
Free, MIT license. Requires PHP and Composer; the required PHP version is not specified in the README.

## What it is not
Not a CMS nor a ready-to-use application.
The README publishes no performance measurements or compatibility guarantees.

## Alternatives
No alternative named in the README.

## For you
Skip it: a PHP web framework, far from a data or AI stack generally in Python.
