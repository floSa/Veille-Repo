# whatwg/html

> **Repository of the HTML standard**, for browser implementers and contributors.

## The problem
Without a common standard, browsers would interpret pages differently.

## What it actually does
The entire text of the specification lives in the source file.
A Makefile turns it into the published page, with dated review drafts.
The tests live separately, in web-platform-tests.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> SRC["source"]
  SRC --> HD["html-dfn.js"]
  HD --> LF["link-fixup.js"]
  MK --> RD["review-drafts"]
  SRC --> ST["styles.css"]
  SRC --> DM["demos"]
```

## Trying it
No command in the README: see the contribution guide.

## Cost and gotchas
Free. Source file too large for GitHub blame: go through searchfox.

## What it is not
Not an HTML tutorial or a library.

## Alternatives
None named in the README.

## For you
Skip: a normative document, consult it only to settle a web parsing detail.
