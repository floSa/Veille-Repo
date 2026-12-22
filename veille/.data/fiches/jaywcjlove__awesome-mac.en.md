# jaywcjlove/awesome-mac

> **Annotated list of macOS software** sorted by use, for Mac users.

## The problem
Finding a reliable macOS application for a specific use means digging through stores and forums.

## What it actually does
A README organized by category: editors, developer tools, AI, communication, utilities.
Icons indicate open source, free of charge and presence on the App Store.
There are translations, side lists and a feed of new additions.

## How it is wired
```mermaid
flowchart TD
  contrib["docs/CONTRIBUTING.md"] --> readme["README.md"]
  readme --> cli["command-line-apps.md"]
  readme --> plugins["editor-plugin.md"]
  readme --> feed["feed/feed.md"]
  feed --> xml["feed/feed.xml"]
  readme --> site["idoc.yml"]
```

## Trying it
No documented command: you read the README.

## Cost and gotchas
The list is free (CC0), but many of the applications cited are paid.

## What it is not
Not an evaluation: descriptions are short and some open source links may point to the wrong repository. Useless outside macOS.

## Alternatives
No direct alternative repository; the README cites complementary lists without detailing them.

## For you
Only useful for equipping a Mac; nothing for data or MLOps that justifies following it.
