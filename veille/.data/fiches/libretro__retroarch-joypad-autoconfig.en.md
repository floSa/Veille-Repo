# libretro/retroarch-joypad-autoconfig

> **Database of controller profiles** for RetroArch, fed by user contributions.

## The problem
Each controller declares its buttons differently; configuring them one by one is tedious.

## What it actually does
Stores `.cfg` files that map physical buttons to the virtual RetroPad.
One folder per input driver; RetroArch chooses by vendor, product and name.
CI checks that there are no duplicates.

## How it is wired
```mermaid
flowchart TD
  UD["udev"] --> RA["RetroArch"]
  DI["dinput"] --> RA
  XI["xinput"] --> RA
  AN["android"] --> RA
  VR[".verify_duplicate_profiles.rb"] --> CI[".gitlab-ci.yml"]
```

## Trying it
No documented command: generate the profile from RetroArch (`Save Controller Profile`) then submit a pull request.

## Cost and gotchas
Free. Only submit profiles for controllers you own, with no duplicate of the vendor, product and name triplet.

## What it is not
Not software: these are only configuration files.
Without RetroArch, they have no direct use.

## Alternatives
None named in the README.

## For you
Skip it: game configuration data, of no interest to a data or MLOps profile.
