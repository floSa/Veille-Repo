# mxgmn/WaveFunctionCollapse

> **C# program** generating images locally similar to an example, for procedural content creators.

## The problem
Generating levels or textures by hand that are consistent with a given style takes a long time.
Classic texture synthesis does not guarantee that every local pattern exists in the example.

## What it actually does
It counts the NxN patterns of the input image, then step by step reduces the possibilities of the least uncertain cell and propagates the constraints.
Two models: overlapping patterns (a single bitmap) or tiles with adjacency rules and symmetries.
The algorithm extends to higher dimensions and accepts constraints set in advance.

## How it is wired
```mermaid
flowchart TD
  S["samples.xml"] --> P["Program.cs"]
  P --> O["OverlappingModel.cs"]
  P --> T["SimpleTiledModel.cs"]
  X["tilesets XML"] --> T
  O --> M["Model.cs"]
  T --> M
  M --> I["images générées"]
```

## Trying it
```bash
dotnet run --configuration Release WaveFunctionCollapse.csproj
```

## Cost and gotchas
.NET Core required, standard library only. Propagation can lead to a contradiction: the program does not guarantee finishing with an output.
License not identified by GitHub, to be read before reuse.

## What it is not
Not quantum computing: the coefficients are real, the inspiration is only metaphorical.
Not suited to large color textures, according to the author.

## Alternatives
- Kollapse: Kotlin library, if you work on the JVM.
- MarkovJunior: contains a 3D tile model with many examples.

## For you
Watch: an elegant technique for constrained generation, useful for spatial synthetic data, but outside daily data and MLOps work.
