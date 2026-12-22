# byquangthanh/valentine.github.io

> **Playful web page** to ask someone to be your Valentine.

## The problem
Wanting to ask the question in a fun way rather than by message.

## What it actually does
Static HTML, CSS and JavaScript site, one page per step of the date.
The "No" button reacts in a surprising way.
The last page plays `congratulations.mp3`.

## How it is wired
```mermaid
flowchart TD
  A["index.html"] --> B["food.html"]
  B --> C["activities.html"]
  C --> D["date.html"]
  D --> E["lastpage.html"]
  E --> F["thankyou.html"]
  G["congratulations.mp3"] --> F
```

## Trying it
No command documented: visit https://byquangthanh.github.io/valentine.github.io/.

## Cost and gotchas
Free. Without a license, reuse is not authorized by default.

## What it is not
It is not a reusable or configurable tool.

## Alternatives
None named in the README.

## For you
Skip, as it is a joke with no technical interest.
