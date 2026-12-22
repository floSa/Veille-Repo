# dlemstra/Magick.NET

> .NET binding for ImageMagick to manipulate images without installing it.

## The problem
Processing many image formats in .NET without installing ImageMagick on the machine.

## What it actually does
NuGet packages that embed the native library, in Q8, Q16 or HDRI.
Variants per platform, AnyCPU and OpenMP.
Bridges to System.Drawing, WPF and Avalonia.

## How it is wired
```mermaid
flowchart TD
  CORE["Magick.NET.Core"] --> MN["Magick.NET"]
  MN --> NAT["Magick.Native"]
  MN --> SD["SystemDrawing"]
  GEN["SourceGenerator"] --> MN
  MN --> PUB["publish NuGet"]
  TST["tests"] --> MN
```

## Trying it
No command documented in the README: install a NuGet package, for example `Magick.NET-Q8-x64`.

## Cost and gotchas
Free, Apache-2.0. The OpenMP packages require an external runtime on Linux and macOS.

## What it is not
Not a Python library.
Development builds are not recommended in production.

## Alternatives
No alternative named in the README.

## For you
Skip it: only useful in .NET, Python has its own bindings.
