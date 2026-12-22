# Aglglg/No-Reload-Mod-Manager

> **Mod manager** for XXMI or 3dmigoto games that changes skins without reloading.

## The problem
Changing a mod forces a game reload and manual folder management.

## What it actually does
A Flutter app: mod groups, shortcuts, XInput gamepads, state saving.
Modifies `.ini` files with `if-endif` blocks through a C++ library, with a backup first.
Simulates key presses and mouse movements to switch mods live.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> tabs["lib/tabs"]
  tabs --> mm["mod_manager.dart"]
  mm --> ini["ini_handler_bridge.dart"]
  ini --> ih["IniHandler.cpp"]
  tabs --> hk["hotkey_handler.dart"]
  hk --> kp["keypress_simulator_manager.dart"]
  kp --> wine["lib/linux_wine_helper"]
```

## Trying it
No command: download the installer, run it, then Alt+W in game and check the Mods path.

## Cost and gotchas
Use at your own risk, liability for accounts excluded. Some antivirus software flags the binary. The mods' `.ini` files are modified; use the Restorer before redistributing them.

## What it is not
It is not a mod loader: you need XXMI or 3dmigoto.
It does not protect against a sanction from the game.

## Alternatives
No alternative named in the README.

## For you
Skip: a game customisation tool, outside data and AI.
