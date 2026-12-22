# microsoft/WPF-Samples

> **Official WPF samples** illustrating Windows APIs in .NET, for desktop developers.

## The problem
Understanding a WPF API from the reference alone is slow without a runnable example.

## What it actually does
Projects grouped by theme (data binding, graphics, animation, styles, documents, interop, accessibility), targeting .NET 10. Branches cover earlier versions, including .NET Framework 4.7.2.

## How it is wired
```mermaid
flowchart TD
  sln["WPFSamples.sln"] --> gs["Getting Started"]
  sln --> apps["Sample Applications"]
  gs --> db["Data Binding"]
  gs --> styles["Styles et Templates"]
  db --> gfx["Graphics"]
  styles --> anim["Animation"]
```

## Trying it
```bash
git clone https://github.com/microsoft/WPF-Samples
dotnet build
```

## Cost and gotchas
Free. Windows, Visual Studio 2026 and the .NET 10 SDK required; the C++ projects do not build with `dotnet build`.

## What it is not
Not reference applications: some samples ignore accessibility best practices.

## Alternatives
None named in the README.

## For you
Ignore: native Windows interfaces, outside the data, AI and MLOps scope.
