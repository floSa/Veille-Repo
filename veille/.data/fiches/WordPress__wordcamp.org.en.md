# WordPress/wordcamp.org

> **WordPress multisite platform** that runs the WordCamp conferences and WordPress meetups.

## The problem
Each WordCamp needs a site and logistics tools.
A shared platform avoids recreating them for every edition.

## What it actually does
Hosts themes and plugins in `public_html/wp-content`.
Routes events and groups through sunrise files.
Launches PHP-FPM and a MariaDB seeded with a development SQL file.
Checks quality with PHPUnit, Playwright and Git hooks.

## How it is wired
```mermaid
flowchart TD
  DC["docker-compose.yaml"] --> DF["Dockerfile.php-fpm"]
  DC --> DM["Dockerfile.mariadb"]
  DM --> DB["wordcamp_dev.sql"]
  DF --> PH["public_html/wp-content"]
  SUN["sunrise-events.php"] --> PH
  E2E["tests/e2e"] --> PH
```

## Trying it
No command documented in the README: it points to a Docker setup guide.

## Cost and gotchas
Docker needed for the local environment. Vulnerabilities to be reported via HackerOne.
No licence declared in the catalogue.

## What it is not
Not a generic event management product to install yourself.
It is the code of the WordPress community's platform.

## Alternatives
None cited in the README.

## For you
Skip: PHP code very specific to one community, with nothing to add for data or MLOps.
