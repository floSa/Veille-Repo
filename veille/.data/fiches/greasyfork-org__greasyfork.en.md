# greasyfork-org/greasyfork

> **Application behind the Greasy Fork site**, a repository of user scripts and styles for browsers.

## The problem
Sharing, updating and moderating user scripts requires a platform.

## What it actually does
Publishes, searches and syncs scripts and styles.
Offers discussions, reporting, moderation and translations.
Rails application with Turbo, Vite, MySQL, Sidekiq and Elasticsearch.

## How it is wired
```mermaid
flowchart TD
  C["app/controllers"] --> MO["app/models"]
  C --> SV["app/services"]
  C --> V["app/views"]
  V --> JS["app/javascript"]
  MO --> DB["db/schema.rb"]
  SV --> LI["lib/script_importer"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Hosting an instance requires Ruby, MySQL or MariaDB, Redis and Elasticsearch.

## What it is not
Not a browser-side script manager.
Not designed as a turnkey product to self-host.

## Alternatives
No alternative named in the README.

## For you
Skip: the code of a Rails community site, with no data value; you use the site itself instead.
