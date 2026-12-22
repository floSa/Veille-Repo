# ValveSoftware/Proton

> Wine-based compatibility **layer** for launching Windows games through Steam on Linux.

## The problem
Windows-only games do not start on Linux.

## What it actually does
Proton relies on Wine and components such as DXVK and vkd3d-proton.
`lsteamclient` relays Steam API calls between the Windows game and the Steam client.
Environment variables adjust behaviour per game (logging, rendering, NVAPI).
The source code is for advanced users; others use the version shipped by Steam.

## How it is wired
```mermaid
flowchart TD
  G["Jeu Windows"] --> W["Wine"]
  W --> R["winISteamRemoteStorage.c"]
  R --> P["steamclient_private.h"]
  R --> D["steamclient_generated.c"]
  D --> S["Client Steam"]
  M["steamclient_main.c"] --> S
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/ValveSoftware/Proton.git proton
mkdir ../build && cd ../build
../proton/configure.sh --enable-ccache --build-name=my_build
make
```

## Cost and gotchas
Free. Building goes through Docker or Podman and many submodules.
Multiple licences per component: to be respected if you redistribute a build. 5,277 open issues.

## What it is not
Not a hardware emulator nor software you need to compile in order to play: Steam already provides Proton.
Compatibility varies from game to game.

## Alternatives
None named in the README.

## For you
Only useful for gaming on Linux; no payoff for a data or MLOps profile.
