# phalcon/cphalcon

> **PHP web framework shipped as a C extension**, for PHP developers who want to use fewer resources.

## The problem
A framework written in PHP is reloaded and interpreted by the application, which costs time and memory.
Phalcon moves the framework into a native extension.

## What it actually does
The code is written in Zephir in `phalcon/` (Mvc, Db, Filter, Support), then compiled to C in `ext/phalcon`.
A C kernel (`ext/kernel`) accompanies the generated code. Unit tests, database tests and benchmarks validate the extension.
Binaries are available for Windows, Linux, FreeBSD and macOS.

## How it is wired
```mermaid
flowchart TD
  A["phalcon/Mvc"] --> E["phalcon/Contracts"]
  B["phalcon/Db"] --> E
  E --> F["ext/phalcon code genere"]
  G["ext/kernel"] --> F
  H["ext/config.m4"] --> F
  I["tests/unit"] --> F
```

## Trying it
```bash
pie install phalcon/cphalcon
```

## Cost and gotchas
You need PHP and the right to install an extension, which shared hosting often refuses.
PECL is deprecated: go through PIE.

## What it is not
It is not a Composer package that you read and modify in PHP.
Contributing to the core requires learning Zephir.

## Alternatives
No alternative named in the README.

## For you
Skip it for a data / AI profile: it is a PHP web architecture choice, unrelated to training or serving models.
