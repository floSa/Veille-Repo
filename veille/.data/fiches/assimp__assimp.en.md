# assimp/assimp

> C++ library that loads more than 40 3D formats into a common memory structure.

## The problem
Each 3D format (OBJ, FBX, glTF...) has its own reader. Without a common layer, you rewrite the import for each one.

## What it actually does
Imports more than 40 formats into an in-memory scene, then applies post-processing steps (triangulation, normals, optimization). Exports to a growing number of formats. Provides a C API, a command-line tool, and ports (Python, .NET, Rust, JVM, etc.).

## How it is wired
```mermaid
flowchart TD
  A["Application"] --> B["API C++ / CApi"]
  B --> C["Common (ImporterRegistry, IOSystem)"]
  C --> D["AssetLib (OBJ, FBX, glTF)"]
  D --> E["Scène en mémoire"]
  E --> F["PostProcessing"]
  F --> G["Exporters"]
```

## Trying it
```bash
git clone https://github.com/assimp/assimp
cd assimp
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug -DASSIMP_BUILD_TESTS=ON -DASSIMP_INSTALL=OFF -S . -B build
cmake --build build --target unit
ctest --test-dir build -C Debug -j12
```

## Cost and gotchas
Free. You need CMake, Ninja and a C++ compiler. The license is present but not identified by GitHub: read the LICENSE file before any commercial use. More than 600 open issues.

## What it is not
Not a rendering engine nor a 3D editor: only import, export and post-processing. The ports to other languages are side projects.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: only useful if your AI pipeline ingests 3D data (vision, simulation), otherwise off topic.
