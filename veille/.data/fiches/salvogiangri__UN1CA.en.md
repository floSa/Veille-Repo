# salvogiangri/UN1CA

> Build system for a modified Samsung Galaxy firmware, for advanced users.

## The problem
Stock firmware ships useless apps and reserves recent features for high-end models.

## What it actually does
The scripts download and extract the firmware, apply mods, patches and debloating, then produce a flashable zip for the target device. The result includes the Galaxy AI features and also workarounds for integrity checks (Play Integrity, key attestation).

## How it is wired
```mermaid
flowchart TD
  ENV["buildenv.sh"] --> ZIP["build_flashable_zip.sh"]
  TGT["target/a53x/config.sh"] --> ZIP
  ZIP --> MOD["apply_modules.sh"]
  MOD --> MODS["unica/mods"]
  MOD --> PAT["unica/patches"]
  SEC["security"] --> ZIP
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, GPL-3.0. Flashing requires unlocking the device, with a risk of bricking and losing the warranty. Some options require a valid keybox, and bypassing attestation violates the services' terms.

## What it is not
It is neither official nor finished firmware: the project says it is work in progress.

## Alternatives
None named in the README.

## For you
Skip: risky phone modification, unrelated to data.
