# tomakino/LyricProvider

> **Android Xposed modules that provide lyrics from many music players.**

## The problem
Lyrics stay locked inside each music application. An external display cannot retrieve them uniformly.

## What it actually does
Offers one module per application (Apple Music, NetEase, QQ Music, Spotify, Poweramp, MusicFree, etc.). Generic providers cover online search, the Meizu format and car mode lyrics. Depending on the platform, the text is synced word by word and translated. Documentation in Chinese.

## How it is wired
```mermaid
flowchart TD
  BL["build-logic/convention"] --> AM["platform/apple-music"]
  CB["common/base"] --> AM
  CC["common/codec"] --> NE["platform/163-music"]
  CB --> PA["platform/poweramp"]
  CB --> CP["universal/cloud-provider"]
  PM["protocol/meizu"] --> MP["universal/meizu-provider"]
  PC["protocol/car"] --> CA["universal/car-provider"]
```

## Trying it
No command documented. Install the APK from the Releases, enable it in LSPosed, choose the target applications, then restart them.

## Cost and gotchas
Requires an Android device with LSPosed (modified system access). The NetEase module requires modern API 101 or later; the others remain on the Legacy API. Some apps require car lyrics mode.

## What it is not
It is neither a music player nor a standalone lyrics display. Does not work without an Xposed framework. It injects code into third-party applications.

## Alternatives
None cited in the README.

## For you
Skip: a personal Android utility, unrelated to data or MLOps.
