# manna-harbour/miryoku

> An ergonomic, minimal keyboard layout, for users of programmable keyboards.

## The problem
Conventional layouts require large finger movements, especially on small keyboards.

## What it actually does
The repository describes the layers and the reference manual of the layout. The implementations (QMK, ZMK, KMonad, KMK) live in separate repositories.

## How it is wired
```mermaid
flowchart TD
  M["Miryoku"] --> L["data/layers"]
  M --> MP["data/mapping"]
  M --> R["docs/reference"]
  M --> Q["Miryoku QMK"]
  M --> Z["Miryoku ZMK"]
```

## Trying it
No documented command.

## Cost and gotchas
Free, but you need a compatible keyboard and time to learn it.

## What it is not
It is not firmware. The README contains little more than links.

## Alternatives
None named in the README.

## For you
Skip it: keyboard ergonomics, unrelated to your job.
