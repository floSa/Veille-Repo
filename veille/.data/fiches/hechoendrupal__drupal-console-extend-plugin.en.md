# hechoendrupal/drupal-console-extend-plugin

> **Composer plugin** that discovers the Drupal Console commands provided by installed packages.

## The problem
Commands shipped by third-party packages must be detected without manual configuration.

## What it actually does
`Installer.php` hooks into Composer.
`ExtenderManager` and `Extender` find the commands to expose and register them.

## How it is wired
```mermaid
flowchart TD
  CJ["composer.json"] --> IN["src/Installer.php"]
  IN --> DI["DrupalConsoleInstaller.php"]
  IN --> EM["ExtenderManager.php"]
  EM --> EX["src/Extender.php"]
  PQ["phpqa.yml"] --> EM
```

## Trying it
```bash
composer require drupal/console-extend-plugin
```

## Cost and gotchas
Free. You need PHP and Composer. Last push in September 2023, licence not declared.

## What it is not
It is not Drupal Console: only the discovery mechanism.

## Alternatives
No alternative named in the README.

## For you
Skip: PHP plumbing for Drupal, inactive and of no data interest.
