# thephpleague/commonmark

> Extensible Markdown parser in PHP, compatible with CommonMark and GitHub-Flavored Markdown.

## The problem
Converting Markdown to HTML in a PHP application while respecting the specification.

## What it actually does
`CommonMarkConverter` converts CommonMark to HTML; `GithubFlavoredMarkdownConverter` adds autolinks, tables, task lists and strikethrough. `html_input` and `allow_unsafe_links` options for untrusted content. Extensions and integrations (Laravel, Symfony, Drupal, Twig).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  M["Texte Markdown UTF-8"] --> C["CommonMarkConverter"]
  M --> G["GithubFlavoredMarkdownConverter"]
  C --> H["HTML"]
  G --> H
  X["Extensions"] --> C
```

## Trying it
```bash
composer require league/commonmark
composer test
./tests/benchmark/benchmark.php
```

## Cost and gotchas
Free, BSD-3-Clause. PHP 7.4 or later with `mbstring` required. For user-generated content, set `html_input` and `allow_unsafe_links`; add HTML Purifier if raw HTML is allowed. A single main maintainer.

## What it is not
Not a converter for encodings other than UTF-8 and ASCII. A minor update can change the HTML produced.

## Alternatives
No alternative named in the README (the reference port commonmark.js is cited as the basis).

## For you
Ignore: PHP library, outside your data / AI / MLOps stack.
