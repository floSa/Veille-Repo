# json-api/json-api

> **Source code of the JSON:API specification site, for designing APIs in JSON.**

## The problem
Without a convention, every JSON API reinvents the structure of its responses.

## What it actually does
Publishes the specification of the `application/vnd.api+json` type on jsonapi.org.
Contains several versions in Markdown, validation schemas and extensions.
The site is built with Jekyll and published by GitHub Pages.

## How it is wired
```mermaid
flowchart TD
  f11["_format/1.1/index.md"] --> ns["normative-statements.json"]
  extd["extensions"] --> f11
  sch["_schemas/1.0/schema.json"] --> val["validator.js"]
  cfg["_config.yml"] --> lay["_layouts/page.html"]
  lay --> f11
```

## Trying it
```bash
bundle
bundle exec rake preview:browser
```

## Cost and gotchas
Free, under CC0-1.0. Ruby and Bundler are only needed to preview the site.

## What it is not
Not a server or client library.
The README, outdated on some points, says the standard is still in development.

## Alternatives
No alternative named in the README.

## For you
Worth consulting when you have to settle the format of an API that serves data or predictions.
