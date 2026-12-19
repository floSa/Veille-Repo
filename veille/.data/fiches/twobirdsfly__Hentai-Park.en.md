# twobirdsfly/Hentai-Park

> Client application that aggregates adult content from third-party sites, for adults only, mainly on Android.

## The problem
Searching, reading and following content spread across many sites forces you to jump from one to another.

## What it actually does
Multi-site search, reading and viewing, favorites with new-release tracking, offline download, CBZ and PDF export, translation, app lock, `.parkbak` backup. The content comes from third-party sites and is not hosted. Only the Android phone version is recommended; other platforms are at prototype stage.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  U["Utilisateur"] --> APP["Application HentaiPark"]
  APP --> S["Sites tiers"]
  APP --> LOC["Favoris, progression, téléchargements"]
  APP --> BK["Sauvegarde .parkbak"]
  APP --> AI["Service IA choisi : Taverne"]
```

## Trying it
No command documented: install the Android APK from the releases page.

## Cost and gotchas
Free, AGPL-3.0. Conversations in the "Taverne" feature go to the chosen AI service and may cost money. Image search sends the image to the chosen service. The README is in Chinese.

## What it is not
Not a content host. Not a stable project: the maintainer says the update pace has slowed.

## Alternatives
No alternative named in the README.

## For you
Ignore: unrelated to your data/AI work; adult content, use at your own responsibility under local law.
