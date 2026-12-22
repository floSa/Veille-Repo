# PyO3/pyo3

> **Rust and Python bindings** to write native extensions or embed Python.

## The problem
Critical Python loops are slow and writing extensions in C is risky.

## What it actually does
Macros expose Rust functions and classes as Python modules.
It also lets you run Python from a Rust binary.
Supports CPython, PyPy and GraalPy; tools such as polars, orjson and tokenizers use it.

## How it is wired
```mermaid
flowchart TD
  MAC["pyo3-macros"] --> MB["pyo3-macros-backend"]
  MB --> SRC["src"]
  BC["pyo3-build-config"] --> FFI["pyo3-ffi"]
  FFI --> SRC
  SRC --> TY["src/types"]
  PT["pytests"] --> SRC
```

## Trying it
```bash
python -m venv .env
source .env/bin/activate
pip install maturin
maturin init --bindings pyo3
maturin develop
```

## Cost and gotchas
Free. Requires Rust 1.85 or later. To embed Python, a shared library is required (`python3-dev`).
Measure performance with `maturin develop --release`.

## What it is not
Not a compiler that speeds up existing Python.
You have to write Rust.

## Alternatives
- PyO3/setuptools-rust: a setuptools plugin if you keep a classic build chain.
- PyO3/rust-numpy: a complement for the NumPy API, not a substitute.

## For you
Adopt: it is the direct route to speed up a hot spot in a data or ML pipeline while staying in Python.
