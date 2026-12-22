# littlefs-project/littlefs

> **A small power-loss resilient file system** for microcontroller flash memory.

## The problem
A power cut during a write can corrupt flash, which also wears unevenly.

## What it actually does
Copy-on-write: after a power cut, the last valid state is recovered.
Spreads wear across blocks and works around bad blocks.
Bounded RAM, no unbounded recursion, in C99; you supply the read, program, erase and sync functions.

## How it is wired
```mermaid
flowchart TD
  app["Application"] --> cfg["struct lfs_config"]
  cfg --> core["lfs.c"]
  core --> util["lfs_util.c"]
  core --> bd["fonctions de bloc utilisateur"]
  tests["tests/"] --> core
  emu["bd/ émulation"] --> tests
```

## Trying it
```bash
make test
./scripts/test.py --help
```

## Cost and gotchas
Free, BSD-3-Clause. If `sync` does not flush the caches, integrity is no longer guaranteed. 652 open issues.

## What it is not
It is not a system a PC can read natively.
It is not a flash driver.

## Alternatives
- SPIFFS: probably faster on small memories, with static wear levelling.
- ChaN's FatFs: interoperable with PCs but not power-loss resilient.
- Dhara: translation layer for NAND flash.

## For you
Skip it, unless you have an embedded project collecting data from a sensor.
