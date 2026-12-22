# quadural/MoreRealistic_FS25

> **Realistic physics mod** for Farming Simulator 25, aimed at players demanding about driving.

## The problem
The author considers the base game's driving unrealistic: gearboxes, traction, masses.
Working and harvesting speeds do not reflect reality.

## What it actually does
Replaces the game mechanics with Lua scripts: rolling resistance, tyres, gravity, transmissions.
Provides XML files for tyres, crops and vehicles.
Makes combine harvester speed depend on crop throughput and power.
CI checks that the delivered ZIP matches the sources.

## How it is wired
```mermaid
flowchart TD
  desc["modDesc.xml"] --> scripts["scripts Lua"]
  desc --> data["data XML"]
  scripts --> data
  help["help/tractorConversion.xml"] --> data
  test["tools/Test-ModPackage.ps1"] --> desc
```

## Trying it
No command documented: download `MoreRealistic.zip`, copy it without extracting into the game's `mods` folder, then select it.

## Cost and gotchas
Requires Farming Simulator 25. GitHub's "Download ZIP" archive is not installable.
Do not rename the file: third-party integrations use it as an identifier.

## What it is not
Not a finished mod: alpha version, with no promise of updates.
Does not convert all of the game's equipment nor the expansions.

## Alternatives
None cited in the README.

## For you
Skip: a game mod with no declared license, nothing to reuse for data or AI work.
