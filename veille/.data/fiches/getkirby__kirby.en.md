# getkirby/kirby

> **PHP CMS** with a customizable panel, for developers and site editors.

## The problem
CMSs often impose their content model and editing interface. You want a back office tailored to the project.

## What it actually does
PHP core that handles content and requests, with no mandatory database. Composable admin panel with forms, galleries, articles and spreadsheets, served server-side and by a front-end interface. REST API.

## How it is wired
```mermaid
flowchart TD
  R["router.php"] --> B["bootstrap.php"]
  B --> C["src/Cms"]
  C --> H["src/Http"]
  C --> CFG["config/routes.php"]
  P["src/Panel"] --> F["src/Form"]
  P --> V["views/panel.php"]
  V --> UI["panel/src"]
```

## Trying it
No documented command. This repository is the core: the README points to the Starterkit or Plainkit repositories.

## Cost and gotchas
Kirby is not free software: free trial locally or on a test server, license to buy for going to production. PHP is required.

## What it is not
Not an open source project despite the public code. It is not a site starting point: the folder contains only the core application.

## Alternatives
No alternative named in the README.

## For you
Skip it: a PHP web CMS with a paid license, outside the data and MLOps field.
