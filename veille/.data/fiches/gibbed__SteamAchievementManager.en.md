# gibbed/SteamAchievementManager

> **Desktop application** for modifying the achievements and statistics of a Steam account.

## The problem
Steam does not let you manage your own achievements and statistics.

## What it actually does
A picker lists the games, a manager displays achievements and statistics to modify.
Communicates with the Steam client through a layer of versioned native interfaces.
Open code of a program distributed closed source since 2008.

## How it is wired
```mermaid
flowchart TD
  SC["Client Steam"] --> NW["NativeWrapper.cs"]
  CL["SAM.API/Client.cs"] --> NW
  NW --> CB["Callbacks"]
  CL --> PK["SAM.Picker/GamePicker.cs"]
  CL --> MG["SAM.Game/Manager.cs"]
```

## Trying it
No documented command: download the latest published release.

## Cost and gotchas
Steam running and account signed in are mandatory. Modifying your achievements is at your own risk on your account.

## What it is not
Not a backup or game tracking tool. No affiliation with Valve announced.

## Alternatives
None named in the README.

## For you
Skip it: a gaming utility, of no professional interest.
