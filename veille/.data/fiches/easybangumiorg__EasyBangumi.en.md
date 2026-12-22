# easybangumiorg/EasyBangumi

> Android anime player with addable sources, a Jetpack Compose learning project.

## The problem
Bringing together search, tracking and playback of anime from sources chosen by the user.

## What it actually does
Search, favorites, history, sped-up playback, casting and download.
Content sources are JS scripts with a plugin marketplace.
No video is provided.

## How it is wired
```mermaid
flowchart TD
  APP["app"] --> EP["easy-player2"]
  APP --> UP["lib_upnp"]
  APP --> IS["inner_source"]
  TL["tools"] --> IS
  GR["gradle"] --> BSR["buildSrc"]
  BSR --> APP
```

## Trying it
No command documented: the project provides no package or download, you have to build it.

## Cost and gotchas
Free, GPL-3.0. The legality of the content you add is your responsibility; documentation in Chinese.

## What it is not
Not a streaming service.
Not an officially distributed application.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: mobile leisure, with nothing for data or AI.
