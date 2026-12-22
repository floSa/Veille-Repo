# runjuu/InputSourcePro

> **macOS utility that switches the input language** according to the active app or site.

## The problem
People who write in several languages often type in the wrong layout after switching applications.

## What it actually does
Input source per application or per site, on-screen indicator, forced English punctuation.
Also toggles the function key mode per application and offers shortcuts.

## How it is wired
```mermaid
flowchart TD
  AD["AppDelegate.swift"] --> AV["ApplicationVM.swift"]
  AV --> AX["Accessibility.swift"]
  AV --> IS["InputSourceVM.swift"]
  IS --> SW["InputSourceSwitcher.swift"]
  AV --> IV["IndicatorVM.swift"]
  IV --> FW["FloatWindowController.swift"]
  PV["PreferencesVM.swift"] --> MS["MainStorage.swift"]
```

## Trying it
```bash
brew install --cask input-source-pro
```

## Cost and gotchas
Free, macOS only, access to the accessibility APIs. Compiling requires Xcode 27 or newer.

## What it is not
Not a keyboard or an input method: it selects the system's ones.

## Alternatives
None named in the README.

## For you
Skip it unless you alternate between several alphabets on Mac: personal comfort, nothing for the job.
