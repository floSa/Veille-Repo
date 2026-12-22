# godotengine/godot-cpp

> Official **C++ bindings** for the GDExtension API, to extend the Godot game engine.

## The problem
Writing native code for Godot from the raw C interface is long and error-prone.

## What it actually does
Generates the C++ classes from the JSON description of the Godot API.
Builds with SCons or CMake a library to link into your extension.
Lets you target an API version, starting from Godot 4.3 for version 10.

## How it is wired
```mermaid
flowchart TD
  API["extension_api json"] --> BG["binding_generator.py"]
  BG --> INC["include/godot_cpp"]
  SC["SConstruct ou CMakeLists.txt"] --> BG
  INC --> SRC["src/godot.cpp"]
  SRC --> TST["test/ extension exemple"]
```

## Trying it
```bash
scons api_version=4.3
godot --dump-extension-api
scons custom_api_file=extension_api.json
```

## Cost and gotchas
The same C++ prerequisites as compiling Godot. An extension targeting 4.4 does not run on 4.3.

## What it is not
It is not the engine itself.
For Godot 3.x, you need the `3.x` or `3.6` branch.

## Alternatives
None named in the README.

## For you
Skip, unless you have a simulation environment under Godot, since this is game development in C++.
