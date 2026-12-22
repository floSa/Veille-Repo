# owen0o0/WebStack

> **WordPress theme** showing a directory of websites as cards, to build a link portal.

## The problem
Publishing a page of categorised addresses without developing your own site.

## What it actually does
Adds a "website" content type to the WordPress admin, with two-level categories.
Favicons are fetched automatically and menus accept FontAwesome icons.
Updating is done by replacing the files.

## How it is wired
```mermaid
flowchart TD
  FN["functions.php"] --> INC["inc/inc.php"]
  INC --> PT["post-type.php"]
  INC --> AJX["ajax.php"]
  INC --> FRM["cs-framework.php"]
  IDX["index.php"] --> HDR["header.php"]
  IDX --> CARD["site-card.php"]
  IDX --> FTR["footer.php"]
```

## Trying it
No documented command: install WordPress 4.4 or later, configure URL rewriting, then upload and activate the theme.

## Cost and gotchas
Free, but you have to host WordPress with PHP 5.7 or 7 and URL rewriting.
In case of a 404 error, save the permalinks again. The "Webstack Pro" versions in circulation are disowned.

## What it is not
Not a standalone site nor a search engine.
Not maintained in its paid "Pro" variant.

## Alternatives
None named in the README.

## For you
Skip: a PHP directory theme adds nothing to a data workflow, unless you have a one-off need for a link portal.
