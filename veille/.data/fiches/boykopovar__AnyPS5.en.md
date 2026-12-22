# boykopovar/AnyPS5

> **A tool that ports PS5 executables to Linux and Windows, without emulation.**

## The problem
A console executable does not run on a PC: the format and system libraries differ.

## What it actually does
A relinker converts the executable to the target's native format.
Implementations of the PRX system libraries are dynamically linked.
A graphics driver and a shader recompiler produce SPIR-V. Controllers, keyboard and mouse are configurable.

## How it is wired
```mermaid
flowchart TD
  P["RelinkerPipeline.cpp"] --> A["CodeInstructionCollector.cpp"]
  P --> G["GamePatch.cpp"]
  P --> N["Exécutable natif"]
  N --> PRX["core/libs/prx"]
  PRX --> D["libSceAgcDriver"]
  R["shader/recompiler"] --> S["SpirvBackend"]
```

## Trying it
No command documented in the README: it points to the usage and build guides, and to a web converter.

## Cost and gotchas
Free. Unsupported states stop the program with an exception.
Users must obtain their binaries legally and respect their licenses.

## What it is not
It is not an emulator, and no game, firmware or key is provided.
Compatibility varies by title; the project is not affiliated with Sony.

## Alternatives
None named in the README.

## For you
Skip: game compatibility engineering, with no data or MLOps use and a delicate legal setting.
