# mozilla/bedrock

> **Source code of mozilla.org**, a Django site useful to its contributors.

## The problem
A large translated institutional site requires a maintainable foundation for its pages and languages.

## What it actually does
Django project that routes to mozorg and firefox applications.
Renders pages with Fluent translations, compiles the front end with webpack, is tested with Playwright.

## How it is wired
```mermaid
flowchart TD
  M["manage.py"] --> U["bedrock/urls.py"]
  U --> MZ["bedrock/mozorg"]
  U --> FX["bedrock/firefox"]
  MZ --> L["lib/l10n_utils"]
  L --> T["l10n/"]
  WP["webpack.config.js"] --> MZ
```

## Trying it
No documented command in the README; see the project documentation.

## Cost and gotchas
Free. Getting started is described outside the README, with Docker according to the repository.

## What it is not
It is not a turnkey reusable CMS: it is Mozilla's site.

## Alternatives
None cited in the README.

## For you
Ignore, unless to study a large-scale internationalized Django site.
