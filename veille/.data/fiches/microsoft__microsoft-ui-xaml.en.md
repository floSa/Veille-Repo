# microsoft/microsoft-ui-xaml

> **Microsoft's WinUI interface layer: controls and styles for Windows applications in C# or C++.**

## The problem
Building a Fluent-style Windows application requires consistent controls, styles and interaction handling. Writing them yourself is expensive.

## What it actually does
WinUI 3 provides the UI controls, shipped with the Windows App SDK, for x86, x64 and ARM. The repository contains the code of many controls (colour picker, charts, ink toolbar, scroll views, breadcrumb) and a XAML compiler. WinUI 2 serves UWP applications. Windows 10 1809 minimum.

## How it is wired
```mermaid
flowchart TD
  app["Application Windows"] --> winui["Couche WinUI"]
  winui --> color["ColorPicker.cpp"]
  winui --> items["ItemsView.cpp"]
  winui --> ink["InkToolbar.h"]
  btn["ButtonManager.cpp"] --> ink
  winui --> compiler["Compilateur XAML"]
  winui --> bread["BreadcrumbBar.cpp"]
```

## Trying it
No command documented in the README: it refers to Microsoft Learn and the WinUI 3 Gallery application.

## Cost and gotchas
Free, but Windows is mandatory and development is in C# or C++. The project sends usage data to Microsoft, except for private builds. Over 2,500 open issues.

## What it is not
Not a cross-platform framework: Windows only. The wiring between controls is not established by the sources provided.

## Alternatives
No alternative named in the README, apart from WinUI 2 for UWP.

## For you
Ignore unless you have to ship a native Windows interface: your data and MLOps work does not go that way.
