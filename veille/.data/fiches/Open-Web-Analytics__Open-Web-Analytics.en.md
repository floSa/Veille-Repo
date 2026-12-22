# Open-Web-Analytics/Open-Web-Analytics

> Self-hosted **web analytics server** in PHP, an alternative to Google Analytics.

## The problem
Commercial analytics tools keep control of your visitors' data.

## What it actually does
Tracks visitors, pages, transactions and actions across several sites with its own JavaScript tracker.
Dashboards, heatmaps, session recording, geolocation.
REST API for administration and data access, extensible modules.

## How it is wired
```mermaid
flowchart TD
  IDX["index.php"] --> ENV["owa_env.php"]
  API["api/index.php"] --> ENV
  CLI["cli.php"] --> ENV
  ENV --> CTL["Core/Controller"]
  CTL --> DB["Core/Db MySQL"]
  ENV --> BASE["modules/Base"]
  BASE --> DOM["modules/Domstream"]
```

## Trying it
```bash
composer install
npm install && npm run build
```

## Cost and gotchas
PHP server and MySQL database to provide. Front-end assets are not versioned: build them after cloning.
One-year cookies by default and session recording: to be configured for GDPR.

## What it is not
It is not a hosted service or a general-purpose data warehouse.

## Alternatives
None named in the README apart from Google Analytics, which it aims to replace.

## For you
Watch if you want raw usage data on your own premises, accessible through an API.
