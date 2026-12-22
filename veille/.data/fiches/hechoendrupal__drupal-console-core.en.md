# hechoendrupal/drupal-console-core

> **Shared base** of the Drupal Console commands, a command-line tool for Drupal.

## The problem
Several Drupal Console projects need the same commands and functions.

## What it actually does
`Application.php` registers the commands and event listeners.
Chain commands read YAML files.
The generators produce files from Twig templates.

## How it is wired
```mermaid
flowchart TD
  BO["DrupalConsoleCore.php"] --> AP["src/Application.php"]
  SY["services.yml"] --> AP
  AP --> CO["src/Command/Command.php"]
  CO --> CH["ChainCommand.php"]
  CO --> GE["GenerateCommand.php"]
  GE --> TR["TwigRenderer.php"]
  CH --> YM["config/chain/site-new.yml"]
```

## Trying it
No command documented.

## Cost and gotchas
Free, a PHP project. Last push in September 2023 and no licence declared in the catalog.

## What it is not
It is not the complete tool, only its core.
The README is a single sentence: the rest comes from the code.

## Alternatives
No alternative named in the README.

## For you
Skip: Drupal tooling in PHP, inactive and unrelated to data or AI.
