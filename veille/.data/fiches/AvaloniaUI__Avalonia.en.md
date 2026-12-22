# AvaloniaUI/Avalonia

> Cross-platform UI **framework** for .NET, close to WPF, in XAML.

## The problem
WPF does not leave Windows, and rewriting an interface for each system is costly.

## What it actually does
Describes the interface in XAML with controls, properties and a styling system.
Native backends cover Windows, macOS, Linux, iOS, Android and WebAssembly.
It provides file access through storage providers specific to each platform.
Extensions exist for Visual Studio and VS Code.

## How it is wired
```mermaid
flowchart TD
  X["XAML"] --> C["Controls"]
  C --> T["TopLevel.cs"]
  P["PlatformManager.cs"] --> W["Avalonia.Win32"]
  P --> N["Avalonia.Native"]
  P --> B["Avalonia.Browser"]
  C --> S["Stockage"]
```

## Trying it
```bash
Install-Package Avalonia
Install-Package Avalonia.Desktop
```
NuGet Package Manager Console commands.

## Cost and gotchas
The framework is under MIT; Avalonia XPF, for porting WPF, is paid per application and per platform.
Requires .NET (outside the list). 2,024 open issues.

## What it is not
Not an exact copy of WPF.
No security bug bounty program.

## Alternatives
None named in the README.

## For you
Useful only in a .NET environment; for a data and AI profile working in Python, the entry cost is not justified.
