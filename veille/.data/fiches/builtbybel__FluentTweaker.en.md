# builtbybel/FluentTweaker

> WinUI 3 utility for tweaking Windows setting by setting, with rollback.

## The problem
Useful Windows settings are scattered and obscure.
The usual tweaking tools apply dozens of changes at once.

## What it actually does
Groups interface, privacy, AI, explorer and performance settings.
Each setting can be inspected before applying and can be undone.
The pages trigger the settings defined in Features, fed by ini files and PowerShell scripts.
It is the culmination of the Winslop then Winslopr lineage.

## How it is wired
```mermaid
flowchart TD
  VIEWS["Views"] --> FEAT["Features"]
  INI["Wintweak2.ini"] --> FEAT
  PLUG["plugins ps1"] --> FEAT
  STORE["store"] --> PLUG
  FEAT --> HELP["Helpers"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, Windows only. No declared license.
The catalog entries for this repository and Winslopr carry the same figures and the same README: probable duplicate.

## What it is not
Not a miracle optimizer or a file cleaner.
The claimed reversibility does not remove the need for a restore point.

## Alternatives
FluentCleaner, by the same author, for file cleaning.

## For you
Skip: a workstation tool unrelated to data or AI.
