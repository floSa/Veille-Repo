# mdn/translated-content-de

> **German translation of MDN Web Docs**, for German-speaking translators and contributors.

## The problem
Reference web documentation must be translated and checked by a dedicated team.

## What it actually does
Contains the pages in German under files/de.
Scripts and a lint check locale, URLs and Markdown before review.
Tasks are found with the l10n-de label.

## How it is wired
```mermaid
flowchart TD
  contrib["CONTRIBUTING.md"] --> files["files/de"]
  hook[".lefthook.yml"] --> lint["markdownlint"]
  lint --> files
  loc["check-document-locale.js"] --> files
  url["check-url-locale.js"] --> files
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free to read. Check the license before reusing the text, for example in a corpus.

## What it is not
It is not the reference English content.
It is not software.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you contribute in German: to consult MDN, the site is enough.
