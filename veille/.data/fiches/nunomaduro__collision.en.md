# nunomaduro/collision

> **PHP package** that makes command-line errors readable, notably under Laravel.

## The problem
Raw PHP stack traces in the console are hard to read.

## What it actually does
Built on Whoops: the `Provider` registers the `Handler`, which hands rendering to the `Writer` with highlighting of code and arguments.
Laravel and PHPUnit adapters plug this rendering into exceptions and test results.
Included in Laravel.

## How it is wired
```mermaid
flowchart TD
  PROV["Provider.php"] --> HAND["Handler.php"]
  HAND --> WRIT["Writer.php"]
  WRIT --> HIGH["Highlighter.php"]
  CSP["CollisionServiceProvider.php"] --> EH["ExceptionHandler.php"]
  EH --> HAND
  CSP --> TC["TestCommand.php"]
  TC --> PRN["DefaultPrinter.php"]
```

## Trying it
```bash
composer require nunomaduro/collision --dev
```

## Cost and gotchas
Free; PHP 8.2 or later. Which version to choose depends on your Laravel, PHPUnit and Pest versions.

## What it is not
Not a production monitoring tool: it is installed as a development dependency.

## Alternatives
None named in the README.

## For you
Skip: PHP ecosystem, unrelated to data or AI.
