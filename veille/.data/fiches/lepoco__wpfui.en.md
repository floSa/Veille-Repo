# lepoco/wpfui

> **Control library** in Fluent style for WPF desktop applications.

## The problem
WPF keeps a dated look by default.
Rebuilding modern themes, navigation and controls by hand is expensive.

## What it actually does
Restyles the basic controls and adds more: navigation, NumberBox, dialogs, snackbar.
Handles light and dark themes, accent colors and window backdrop.
Also provides a notification area icon, syntax highlighting and notifications.
Distributed through NuGet, with a demo gallery.

## How it is wired
```mermaid
flowchart TD
  APP(("Application WPF")) --> TM["ApplicationThemeManager"]
  TM --> RES["ResourceDictionaryManager"]
  APP --> CTL["Controls"]
  APP --> NAV["NavigationView"]
  NAV --> PP["INavigationViewPageProvider"]
  APP --> TRAY["NotifyIcon"]
```

## Trying it
```bash
winget install 'WPF UI'
```
This command installs the gallery; the library is added through NuGet.

## Cost and gotchas
Real need: .NET and WPF, so Windows.
The Segoe Fluent Icons font is not redistributed: add it yourself before Windows 11.

## What it is not
Not a cross-platform framework nor a Microsoft product, even though it takes inspiration from Windows 11.

## Alternatives
None named in the README.

## For you
Skip it: a .NET desktop UI, useless for data pipelines or models.
