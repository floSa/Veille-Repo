# mdn/content

> **The sources of MDN Web Docs**, the collaborative reference on HTML, CSS, JavaScript and web APIs.

## The problem
Without a common reference, documentation on web technologies is scattered and quickly outdated.

## What it actually does
Contains the reference articles, a glossary and learning paths.
Translations are carried by volunteers.
A local server (Fred) previews the site and Rari processes the content.

## How it is wired
```mermaid
flowchart TD
  contrib["Contributor"] --> files["files/en-us"]
  files --> gloss["glossary"]
  files --> learn["learn_web_development"]
  rari["Rari"] --> files
  fred["Fred"] --> files
  reader["Reader"] --> fred
```

## Trying it
```bash
npm i
npm start
```

## Cost and gotchas
Free. Reading happens on developer.mozilla.org; the local preview requires Node and serves on port 5042.
The licence should be checked before reusing or indexing the text.

## What it is not
Not a library nor a dataset prepared for training.
Cloning is only useful for contributing or indexing.

## Alternatives
None cited in the README.

## For you
A reference to consult for a demo interface, and a possible corpus for a code assistant RAG after checking the licence.
