# millida/launcher

> Free cross-platform Minecraft launcher with instance management, a mod catalogue and optional accounts.

## The problem
Installing and managing Minecraft instances, loaders, Java and mods requires a lot of manual work.

## What it actually does
A Tauri 2 application (Rust core, React interface) that downloads the right Java version, installs the game and loaders, and browses a catalogue via Modrinth and CurseForge. Official Microsoft login or a simple username. Friends, skins, notes and hosting go through `api.millida.net`.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[Interface React] --> B[Cœur Rust Tauri 2]
  B --> C[Java + jeu + loaders]
  B --> D[Modrinth / CurseForge]
  B --> E[api.millida.net]
  B --> F[Connexion Microsoft]
```

## Trying it
```bash
curl -fsSL https://launcher-storage.millida.net/setup/install.sh | sh
flatpak install --user https://launcher-flatpak.millida.net/millida-launcher.flatpakref
```

## Cost and gotchas
Free, no ads. Telemetry is on by default, can be disabled in the settings. Account and hosting features depend on the publisher's servers. A fork must change its name and Azure identifier.

## What it is not
Not a Mojang or Microsoft product. Third-party builds are not supported. The GPL licence does not cover the brand or the services.

## Alternatives
No alternative named in the README.

## For you
Ignore: a consumer game launcher unrelated to a data, AI or MLOps profile.
