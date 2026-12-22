# xbmc/xbmc

> **Free media player** Kodi for the living room, on computers, mobiles and TVs.

## The problem
Scattered films, series and music are a pain to browse from a sofa.

## What it actually does
Plays most formats, locally or over the network, and builds a media library with cover art and descriptions.
Playlists, slideshows, weather, live TV (PVR), add-ons and skins.

## How it is wired
```mermaid
flowchart TD
  U["utilisateur"] --> A["Application.cpp"]
  A --> G["GUIWindowManager.cpp"]
  U --> S["InfoScanner.cpp"]
  S --> Sc["scraper.py"]
  S --> D["DatabaseManager.cpp"]
  A --> Ad["AddonManager.cpp"]
  A --> P["PVRManager.cpp"]
```

## Trying it
No command documented: download from the downloads section.

## Cost and gotchas
Free. License not identified by GitHub. Building with CMake depends heavily on the platform.

## What it is not
Not a source of content: it plays yours.
Not a turnkey streaming server.

## Alternatives
not documented

## For you
Skip: living room software, unrelated to a data or MLOps job.
