# psiberx/cp2077-archive-xl

> **Cyberpunk 2077 modding plugin** that loads resources without modifying the game files.

## The problem
Mods that overwrite the same original files conflict with each other.

## What it actually does
Loads custom entity factories and localization texts.
Modifies texts and submesh visibility, adds visual tags.
Declares additions in `xl` files and installs memory hooks.

## How it is wired
```mermaid
flowchart TD
  MN["main.cpp"] --> AP["Application.cpp"]
  AP --> ES["ExtensionService.cpp"]
  ES --> GA["Garment/Extension.cpp"]
  ES --> AS["ArchiveService.cpp"]
  AP --> HK["HookingAgent.cpp"]
  AS --> XL["PlayerBaseScope.xl"]
```

## Trying it
No command documented: install RED4ext 1.31.0+ then extract the release archive into the game folder.

## Cost and gotchas
Requires Cyberpunk 2077 2.5 and redscript 0.5.32+.
Game updates can break the hooks.

## What it is not
Not a content mod: it is a foundation for other mods.
Not official.

## Alternatives
None cited in the README.

## For you
Skip: game modding in C++, with no application to data or AI.
