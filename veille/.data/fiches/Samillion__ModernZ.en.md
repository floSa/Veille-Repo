# Samillion/ModernZ

> Modern **on-screen interface** for the mpv video player, a fork of ModernX.

## The problem
mpv's original interface is bare and hardly customisable.

## What it actually does
A Lua script replaces the OSC: layouts, themes, track and chapter menus, image viewer mode.
Thumbnails with thumbfast and JSON translations.

## How it is wired
```mermaid
flowchart TD
  CONF["modernz.conf"] --> LUA["modernz.lua"]
  ICO["modernz-icons.json"] --> LUA
  LOC["modernz-locale.json"] --> LUA
  OF["open-file.lua"] --> LUA
  PIP["pip_lite.lua"] --> LUA
```

## Trying it
No command: add `osc=no` in `mpv.conf`, then copy `modernz.lua` into `scripts` and the font into `fonts`.

## Cost and gotchas
Free. You need mpv and to disable the original OSC.

## What it is not
It is not a video player.
No keyboard shortcut is defined by default.

## Alternatives
dexeonify/ModernX: the direct ancestor.
zydezu/ModernX: another fork that builds on ModernZ.

## For you
Skip for professional monitoring, since it is a video player comfort.
