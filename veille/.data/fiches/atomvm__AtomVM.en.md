# atomvm/AtomVM

> **Small BEAM virtual machine** for running Erlang and Elixir on microcontrollers.

## The problem
The standard Erlang VM is too heavy for a microcontroller.

## What it actually does
Runs compiled, unmodified BEAM modules on ESP32, STM32, Raspberry Pi Pico, browsers, Linux and macOS.
Implements a subset of the Erlang VM with a reduced standard library.
Libraries are packaged into .avm files.

## How it is wired
```mermaid
flowchart TD
  E["libs/estdlib"] --> K["tools/packbeam"]
  X["libs/exavmlib"] --> K
  EX["examples"] --> K
  K --> L["src/libAtomVM"]
  L --> P["src/platforms"]
  M["CMakeModules"] --> L
```

## Trying it
```bash
mkdir build
cd build
cmake ..
make
./src/AtomVM ./examples/erlang/hello_world.avm
```

## Cost and gotchas
Build with CMake, gperf, erlc, elixirc and rebar3. Use the v0.6.x versions, main may be unstable.

## What it is not
Not a complete Erlang VM: `on_load`, tracing and some functions are missing.
An existing project may not work as is.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have an IoT project in Erlang or Elixir: functional embedded work does not serve data or AI pipelines.
