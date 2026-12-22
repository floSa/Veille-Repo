# truefedex/tv-bro

> Android **browser** designed to be driven with a remote control on a television.

## The problem
Ordinary browsers are painful to use without a touchscreen or a mouse.

## What it actually does
Tabs, bookmarks, voice search, user agent switching, downloads and history. WebView or Gecko engine depending on the variant, with ad blocking.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> C["app/common"]
  W["app/generic WebView"] --> C
  G["app/gecko"] --> C
  A --> AD["adblock/src"]
  AD --> P["public_suffix_list.dat"]
```

## Trying it
No documented command.

## Cost and gotchas
Free. 129 open issues.

## What it is not
Not a browser for computers or phones in the usual sense, and not its own rendering engine.

## Alternatives
not documented

## For you
Skip: television use, unrelated to data or AI.
