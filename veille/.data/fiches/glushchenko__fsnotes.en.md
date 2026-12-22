# glushchenko/fsnotes

> **Native Markdown notes application for macOS and iOS, on ordinary text files.**

## The problem
Note applications lock content into a proprietary database.

## What it actually does
Keeps each note in Markdown or text, with search across more than 10,000 notes.
Handles tags, `[[ ]]` links, AES-256 encryption, Mermaid and MathJax.
Syncs via iCloud Drive or Dropbox, with optional Git backups.

## How it is wired
```mermaid
flowchart TD
  mvc["ViewController.swift"] --> stor["Storage.swift"]
  mvc --> mev["EditTextView.swift"]
  stor --> note["Note.swift"]
  stor --> proj["Project.swift"]
  mev --> ntp["NotesTextProcessor.swift"]
  proj --> git["Repository.swift"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Code under MIT; the version with regular updates is bought on the App Store.

## What it is not
Not available outside the Apple ecosystem, nor a collaborative tool.

## Alternatives
No alternative named in the README.

## For you
A good choice on Mac for technical notes in Markdown versioned with Git; useless elsewhere.
