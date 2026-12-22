# komikku-app/anikku

> Android **anime player** derived from Aniyomi, with a library, tracking and source extensions.

## The problem
Following series across several sources means juggling apps and lists.

## What it actually does
It plays videos with an mpv-based player, organizes the library and offers recommendations.
It syncs with MyAnimeList, AniList and others, and backs up across devices.
It also works on Android TV and Fire TV.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> PC["presentation-core"]
  APP --> DOM["domain/src"]
  DOM --> DATA["data/src"]
  DOM --> API["source-api"]
  LOC["source-local"] --> API
  APP --> I18N["i18n"]
```

## Trying it
No documented command: download the APK from the Releases.

## Cost and gotchas
Free, Android 8 minimum. Content comes from third-party source extensions, whose legality depends on use.

## What it is not
The app hosts no content and is not affiliated with any provider.

## Alternatives
- Aniyomi: the original project, to prefer if you want to stay on the base.

## For you
Skip it, as it is a leisure app with no link to data or AI.
