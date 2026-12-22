# nrfconnect/sdk-nrf

> **Core of Nordic's embedded SDK**, for developing on its radio chips with Zephyr.

## The problem
Developing on radio chips requires protocol stacks, drivers and consistent component versions.

## What it actually does
Gathers subsystems, libraries, drivers, samples and applications. Serves as the west manifest repository that fetches Zephyr and the modules. Configuration through Kconfig and CMake.

## How it is wired
```mermaid
flowchart TD
  W["west.yml"] --> M["modules/"]
  K["Kconfig.nrf"] --> S["subsys/"]
  S --> I["include/"]
  L["lib/"] --> I
  A["applications/"] --> S
  SA["samples/"] --> S
  T["tests/"] --> D["drivers/"]
```

## Trying it
No command documented in the README: see Nordic's official documentation.

## Cost and gotchas
Free to download, but useful only with Nordic hardware. Read the licence before any product.

## What it is not
Not a generic SDK for any microcontroller. The very short README does not describe installation.

## Alternatives
No alternative named in the README.

## For you
Skip: embedded firmware, outside the data and MLOps field unless you have an AI project on a Nordic chip.
