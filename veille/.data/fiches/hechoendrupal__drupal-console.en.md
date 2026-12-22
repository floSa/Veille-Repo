# hechoendrupal/drupal-console

> **Former Drupal command line** to generate code and debug, now discontinued.

## The problem
Writing a Drupal module's boilerplate by hand takes a long time.

## What it actually does
Generates scaffolding from Twig templates and offers debugging and site management commands. The project announces it is discontinued: Drush has taken over these functions.

## How it is wired
```mermaid
flowchart TD
  BI["bin/drupal.php"] --> AP["src/Application.php"]
  AP --> BO["DrupalKernel.php"]
  AP --> SV["config/services"]
  SV --> CG["Command/Generate"]
  CG --> GE["src/Generator"]
  GE --> TW["templates twig"]
```

## Trying it
```bash
drupal
vendor/bin/drupal
drupal init
```

## Cost and gotchas
Requires PHP 5.5.9 or higher and a Drupal installation, via Composer. No more maintenance to expect.

## What it is not
Not a tool to adopt for a new project: its authors declare it finished.

## Alternatives
Drush, cited by the README as its successor.

## For you
Ignore: a discontinued project outside the data and AI field.
