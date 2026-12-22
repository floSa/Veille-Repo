# citizenfx/cfx-server-data

> Official **base resources** for a FiveM or RedM server.

## The problem
A new game server needs minimal resources: maps, player spawning and game modes.

## What it actually does
Each folder is a resource with its `fxmanifest.lua`. `mapmanager` loads maps and modes, `spawnmanager` places players and `baseevents` emits game events.

## How it is wired
```mermaid
flowchart TD
  map["mapmanager"] --> cartes["fivem-map-hipster"]
  map --> mode["basic-gamemode"]
  mode --> spawn["spawnmanager"]
  base["baseevents"] --> mode
  money["money-fountain"] --> data["player-data"]
```

## Trying it
```bash
git submodule add https://github.com/citizenfx/cfx-server-data.git vendor/server-data
ln -s ../vendor/server-data/resources/ 'resources/[base]/'
```

## Cost and gotchas
No declared license. The README announces the repository as finalized and not modifiable; clone with git rather than downloading the ZIP.

## What it is not
It is not the FiveM server itself, nor a project that still actively accepts contributions.

## Alternatives
citizenfx/fivem: the announced destination for the useful parts of this repository.

## For you
Skip: frozen game server resources, of no data interest.
