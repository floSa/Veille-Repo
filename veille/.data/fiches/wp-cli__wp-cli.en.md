# wp-cli/wp-cli

> A **command line** for administering WordPress without a browser, aimed at developers and hosts.

## The problem
Updating plugins or moving a database through the web interface cannot be automated. Across several sites, it is repetitive.

## What it actually does
Installs, activates and updates plugins and themes, configures multisite, imports and exports data.
Performs search-and-replace in the database and flushes transients.
Lets you register custom commands with `WP_CLI::add_command()`.
Provides completion for Bash and ZSH.

## How it is wired
Simplified diagram based on the fact sheet, the supplied diagram being generic.
```mermaid
flowchart TD
  CLI["Commande wp"] --> BOOT["WP_CLI/Bootstrap"]
  BOOT --> DISP["WP_CLI/Dispatcher"]
  CFG["Configurator.php"] --> DISP
  DISP --> CACHE["FileCache.php"]
  DISP --> HTTP["RequestsLibrary.php"]
  DISP --> WP["WordPress"]
```

## Trying it
```bash
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info
chmod +x wp-cli.phar
sudo mv wp-cli.phar /usr/local/bin/wp
```

## Cost and gotchas
Requires PHP 7.2.24 or later, WordPress 4.9 or later and a Unix-like environment, Windows support being limited. A single maintainer is designated.

## What it is not
It is not a hosting tool or a graphical interface. Without a WordPress installation, most commands serve no purpose.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have to script a WordPress site, for instance to publish generated content, since nothing here touches data or AI.
