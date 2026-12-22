# macadmins/nudge

> **A macOS application that pushes users to update their system.**

## The problem
In a fleet of Macs, updates get postponed indefinitely.
Administrators need reminders with controlled deferrals.

## What it actually does
A SwiftUI application with a standard mode and a simple mode, localised.
Reads its preferences from profiles or JSON.
Cross-checks the OS version against available updates to choose what to display.

## How it is wired
```mermaid
flowchart TD
  C["Preferences/PreferencesStructure.swift"] --> P["Preferences.swift"]
  P --> L["UILogic.swift"]
  O["OSVersion.swift"] --> L
  S["SoftwareUpdate.swift"] --> L
  L --> U2["StandardMode.swift"]
  L --> U3["SimpleMode.swift"]
```

## Trying it
No documented command.

## Cost and gotchas
Free, macOS only. The README only shows screenshots: installation and configuration have to be found elsewhere.

## What it is not
It is not a device management tool (MDM): it displays reminders.
It concerns neither Windows nor Linux.

## Alternatives
None named in the README.

## For you
Skip it unless you administer Macs, since the topic is internal IT and not data.
