# mas-cli/mas

> A **command line** for the Mac App Store, for scripting installs and updates.

## The problem
Installing and updating App Store applications by hand cannot be automated.

## What it actually does
Searches, installs, updates and uninstalls applications, with JSON output for several commands.
Update detection has a fast approximate mode and a slower exact mode.
Installation goes through the private CommerceKit and StoreFoundation frameworks.
Integrates with Homebrew Bundle and Topgrade.

## How it is wired
```mermaid
flowchart TD
  MA["MAS.swift"] --> IN["MAS.Install.swift"]
  MA --> SR["MAS.Search.swift"]
  MA --> UP["MAS.Update.swift"]
  SR --> CA["CatalogApp.swift"]
  IN --> CK["CommerceKit"]
  IN --> SF["StoreFoundation"]
```

## Trying it
```bash
brew install mas
mas --help
man mas
```

## Cost and gotchas
Apple account and root rights required to install; Spotlight must index the applications.
`--accurate` mode can hang beyond about a hundred applications, and paid purchases are impossible.

## What it is not
Handles neither system software (see `softwareupdate`) nor iOS and iPadOS applications.
Only works on macOS.

## Alternatives
No alternative named in the README.

## For you
Skip it except for provisioning Macs by script, which remains on the fringe of MLOps.
