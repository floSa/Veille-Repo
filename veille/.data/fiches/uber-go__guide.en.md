# uber-go/guide

> Uber's **Go style guide**, describing conventions and patterns for Go developers.

## The problem
Without shared conventions, a team's Go code diverges and reviews turn into style debates.

## What it actually does
Publishes a conventions document, `style.md`, built from files in the `src` folder.
The README lists community translations, including a French one.

## How it is wired
```mermaid
flowchart TD
  CON["CONTRIBUTING.md"] --> SRC["src/"]
  MK["Makefile"] --> SRC
  CI[".github"] --> SRC
  SRC --> ST["style.md"]
  RM["README.md"] --> ST
```

## Trying it
No documented command: the guide is read in the browser.

## Cost and gotchas
Free, Apache-2.0. The translations are third-party and may lag behind.

## What it is not
Not a linter: it checks nothing by itself.
It reflects Uber's choices, not an official Go standard.

## Alternatives
- rm3l/uber-go-style-guide-fr: the French translation, for reading in French.

## For you
Skip if you do not write Go, since the content does not carry over to Python; adopt it as a reference the day you write a service in Go.
