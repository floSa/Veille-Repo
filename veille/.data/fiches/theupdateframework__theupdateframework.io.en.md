# theupdateframework/theupdateframework.io

> **Sources of the website of The Update Framework**, a specification for secure software updates.

## The problem
The TUF project needs a site for its documentation, adoptions and resources.

## What it actually does
Generates the site with Hugo and the Docsy theme, hosted on Netlify.
Contains overview, FAQ, metadata, list of adopters and publications.
lychee and cspell check links and spelling.

## How it is wired
```mermaid
flowchart TD
  HUGO["hugo.yaml"] --> DOCS["content/en/docs"]
  HUGO --> COMM["content/en/community"]
  ADOPT["data/adoptions.yaml"] --> SHORT["shortcodes"]
  SHORT --> COMM
  HUGO --> NET["netlify.toml"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free to read online.

## What it is not
It is not an implementation of TUF.
It is not a signing tool.

## Alternatives
No alternative named in the README.

## For you
Skip as a repository: to secure model distribution, read the published documentation.
