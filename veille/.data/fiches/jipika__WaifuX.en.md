# jipika/WaifuX

> **macOS application** that brings together still wallpapers, animated ones and anime videos, for enthusiasts.

## The problem
Finding and setting animated wallpapers on Mac means juggling several sites and tools.

## What it actually does
It queries Wallhaven, 4K Wall and MotionBGs, with search, filters and favorites.
It applies a still or animated background, screen by screen, and imports local folders.
An experimental rendering of Wallpaper Engine content (scene, web) exists on Apple Silicon.
Anime sources are configured by the user; favorites synchronization is in progress.

## How it is wired
```mermaid
flowchart TD
  VW["Views"] --> VM["ViewModels"]
  VM --> SV["Services"]
  RU["Rules DataSourceRule"] --> SV
  SV --> BA["BackgroundAgent"]
  BA --> WE["WaifuXWallpaperExtension"]
  ST["SteamService"] --> WE
  WR["wallpaper-video-renderer.swift"] --> WE
  WE --> SS["WaifuXScreenSaver"]
```

## Trying it
```bash
brew tap jipika/waifux
brew install --cask waifux
```

## Cost and gotchas
Free, macOS 14 minimum. Permission to be granted at first launch. Wallhaven may be inaccessible from mainland China, and Wallpaper Engine rendering requires owning a license.

## What it is not
Not an official Wallpaper Engine product nor a content host. It does not turn any website into a wallpaper, and scene rendering does not work on Intel.

## Alternatives
No alternative repository named in the README.

## For you
Personal leisure on Mac, no data or AI use: skip in professional monitoring.
