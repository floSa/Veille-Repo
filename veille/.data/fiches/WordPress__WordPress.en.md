# WordPress/WordPress

> PHP content management system to publish and manage a website.

## The problem
Publishing a site without coding requires an administration interface, themes and content storage.

## What it actually does
Five-minute installation: drop the files, open `wp-admin/install.php`, fill in the database. Automatic or manual update. A plugin API lets you extend the core without modifying it. The README lists the resources (HelpHub, forums, blog).

## How it is wired
```mermaid
flowchart TD
  B["Navigateur"] --> WS["Serveur web et PHP"]
  WS --> IX["index.php"]
  IX --> WI["wp-includes : cœur"]
  IX --> WA["wp-admin"]
  WI --> DB["Base MySQL"]
  WI --> TH["wp-content : thèmes et plugins"]
```

## Trying it
```bash
# Dans le navigateur :
# wp-admin/install.php
# wp-admin/update-core.php
```

## Cost and gotchas
Free, but requires PHP 7.4 or higher (8.3 recommended) and MySQL 5.5.5 or higher (or MariaDB), outside the list of prerequisites. License detected as "unidentified" by GitHub. Do not modify the core.

## What it is not
Not a data/AI tool. The repository is the core of the distribution; themes, plugins and hosting come from elsewhere.

## Alternatives
No alternative named in the README.

## For you
Ignore: a PHP CMS unrelated to your data/AI/MLOps work.
