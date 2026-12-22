# 4sval/FModel

> **An explorer for Unreal Engine game archives in C#, for modders and the curious.**

## The problem
UE4 and UE5 archives are unreadable without a tool able to parse them.

## What it actually does
A WPF desktop application organised in MVVM.
It relies on the CUE4Parse library to read the archives.
It lets you browse, preview and convert assets, with a 3D view in OpenGL.
Local settings and external APIs complete the interface.

## How it is wired
```mermaid
flowchart TD
  Views["Views (XAML)"] --> VM["ViewModels"]
  VM --> CUE["CUE4Parse"]
  VM --> CP["Creator Package"]
  VM --> IMG["ImGuiController.cs"]
  IMG --> SH["OpenGL Shaders"]
  VM --> SET["UserSettings.cs"]
  VM --> API["DynamicApiEndpoint.cs"]
```

## Trying it
No command documented. The README points to external installation instructions.

## Cost and gotchas
Free; a .NET desktop application (WPF), hence designed for Windows. No key or account mentioned by the README.
Extracting assets from a game may breach its terms of use.

## What it is not
Not a game engine or a full mod editor. It only covers Unreal Engine games.

## Alternatives
No alternative named in the README.

## For you
Of no interest to a data or MLOps profile, since it only serves to explore game assets.
