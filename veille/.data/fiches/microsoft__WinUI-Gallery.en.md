# microsoft/WinUI-Gallery

> **Demo application of WinUI 3 controls**, for Windows application developers.

## The problem
Choosing a Windows control from documentation alone, without seeing it or reading its code, slows design down.

## What it actually does
Each page shows a control in action with its markup and code.
Adds pages on design, accessibility and adaptive UI.

## How it is wired
```mermaid
flowchart TD
  APP["App.xaml"] --> PG["Pages/"]
  PG --> SM["Samples/"]
  SM --> CT["Controls/ ControlExample"]
  PG --> HP["ControlInfoDataSource"]
  SG["NavigationPageMapperGenerator"] --> PG
  UI["WinUIGallery.UITests"] --> SM
```

## Trying it
```bash
git clone https://github.com/microsoft/WinUI-Gallery.git
```
Then open `WinUIGallery.slnx` in Visual Studio.

## Cost and gotchas
Visual Studio 2022 or later, with the Windows development component, and Windows 10 or later. In case of a build error, delete `nuget.config`.

## What it is not
Not the WinUI library itself nor an application template: it is a catalogue of examples.

## Alternatives
None named in the README.

## For you
Ignore: Windows UI development, unrelated to a data or AI profile.
