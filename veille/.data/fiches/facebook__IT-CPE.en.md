# facebook/IT-CPE

> Facebook's Chef cookbooks for managing a fleet of macOS, Windows and Linux workstations.

## The problem
Configuring thousands of workstations by hand is unmanageable and produces drift.

## What it actually does
`cpe_init` orchestrates cookbooks dedicated to Munki, profiles, Chrome or AppLocker.
Shared helpers factor out the logic.
The `legacy` and `pantri` folders keep old Python tools.

## How it is wired
```mermaid
flowchart TD
  INIT["cpe_init/recipes/default.rb"] --> MUN["cpe_munki"]
  INIT --> PRO["cpe_profiles"]
  INIT --> CHR["cpe_chrome"]
  INIT --> APL["cpe_applocker"]
  MUN --> HLP["cpe_helpers.rb"]
  HLP --> FBH["fb_helpers"]
```

## Trying it
No documented command.

## Cost and gotchas
You need a Chef infrastructure and Ruby skills. Compatibility targets the latest public versions of the systems.

## What it is not
It is not a turnkey solution: the cookbooks reflect Facebook's needs and require adaptation.

## Alternatives
No alternative named in the README.

## For you
Skip: IT fleet management, distinct from deploying models or pipelines.
