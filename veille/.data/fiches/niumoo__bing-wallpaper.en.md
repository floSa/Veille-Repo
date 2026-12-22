# niumoo/bing-wallpaper

> Daily archive of Bing wallpapers in 4K, to download them by date.

## The problem
Bing changes its image every day and the old ones become hard to find.

## What it actually does
A Java program collects the image of the day and updates the README, a complete list and monthly archives. A static site presents them in Chinese and English. The archive goes back to February 2021.

## How it is wired
```mermaid
flowchart TD
  P["pom.xml"] --> C["src/main"]
  C --> R["README.md"]
  C --> L["bing-wallpaper.md"]
  C --> M["picture archives"]
  L --> D["docs/day"]
  D --> J["docs/js"]
```

## Trying it
No command documented.

## Cost and gotchas
Free. The repository licence grants no rights over the images, which come from Bing.

## What it is not
It is not a free image set for training a model. It is not a wallpaper changer.

## Alternatives
None named in the README.

## For you
Skip it: a decorative collection with uncertain image rights.
