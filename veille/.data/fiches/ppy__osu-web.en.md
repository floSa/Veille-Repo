# ppy/osu-web

> **Web side** of the osu! game, built on Laravel, for its developers and contributors.

## The problem
The game needs a website and an API for accounts, content and translations.
The README says no more.

## What it actually does
According to the code, Laravel routes go through controllers, models and API transformers.
Pages are rendered in Blade and complemented with TypeScript, with background jobs.

## How it is wired
```mermaid
flowchart TD
  R["routes/web.php"] --> H["app/Http"]
  H --> M["app/Models"]
  H --> T["app/Transformers"]
  H --> V["resources/views"]
  V --> JS["resources/js"]
  J["app/Jobs"] --> M
```

## Trying it
No command documented in the README: it points to an installation guide.

## Cost and gotchas
Free, AGPL-3.0 license: a modified service must publish its code. You have to set up the full environment.

## What it is not
Not the game itself nor a generic CMS to reuse as is.

## Alternatives
None cited in the README.

## For you
Skip it, since it is a game's website, interesting only as an example of a large Laravel application.
