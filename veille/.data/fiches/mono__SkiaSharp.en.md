# mono/SkiaSharp

> **.NET bindings for Skia** to draw in 2D on mobile, server and desktop.

## The problem
.NET code has no 2D graphics API common to all platforms.

## What it actually does
Exposes Skia in C# on Android, iOS, macOS, Windows, Linux and WebAssembly, with MAUI and WinUI views and HarfBuzz integration. The native libraries are compiled per platform and a generator produces the bindings.

## How it is wired
```mermaid
flowchart TD
  cake["build.cake"] --> nat["native/"]
  gen["utils/SkiaSharpGenerator"] --> bind["binding/SkiaSharp"]
  nat --> bind
  bind --> views["source/SkiaSharp.Views"]
  views --> maui["source/SkiaSharp.Views.Maui"]
  hb["binding/HarfBuzzSharp"] --> shp["source/SkiaSharp.HarfBuzz"]
```

## Trying it
```bash
nuget install SkiaSharp
```

## Cost and gotchas
Free. On Linux, add the `SkiaSharp.NativeAssets.Linux` package, limited to certain distributions.

## What it is not
Neither a UI framework nor a statistical charting one: a drawing API. Compiling the native code requires many dependencies.

## Alternatives
None named in the README.

## For you
Ignore unless you have a .NET project with image rendering; in Python, it is not your tool.
