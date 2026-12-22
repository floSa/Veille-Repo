# Gzh0821/pvzg_site

> **Website** for a web rewrite of Plants vs Zombies 2, for its players.

## The problem
Players need a place to download the game, read the guides and report bugs.

## What it actually does
Multilingual VuePress site (English, Spanish, Russian, Chinese) with shared components, translations through Crowdin and scripts that check the almanac and the level editor. The game itself lives in another repository; a Docker image allows local deployment.

## How it is wired
```mermaid
flowchart TD
  A[".vuepress config.ts"] --> B["src/en"]
  A --> C["src/components"]
  D["crowdin.yml"] --> B
  E["check-almanac-pages.mjs"] --> B
  A --> F["wrangler.jsonc"]
  G["package.json"] --> A
```

## Trying it
No documented command: the README points to the online game and a Docker image.

## Cost and gotchas
Free. The online version may lag behind and be slow. The Apache licence covers this repository, not the rights to the original franchise.

## What it is not
Not the game's code or an official product of the franchise publisher.

## Alternatives
None cited in the README.

## For you
Skip: an amateur game site, unrelated to data or MLOps.
