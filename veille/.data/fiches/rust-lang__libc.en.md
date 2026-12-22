# rust-lang/libc

> **Raw FFI bindings** to system libraries, for Rust developers working close to the OS.

## The problem
Calling a C function from Rust requires the exact types, constants and signatures of each platform.
Copying them by hand is error-prone.

## What it actually does
The crate exposes at its root the types, constants and functions of the compilation platform.
`src/lib.rs` routes to the target module.
`ctest` generates C tests that `libc-test` runs in CI against the real headers.
The Windows APIs are not there.

## How it is wired
```mermaid
flowchart TD
  C["Cargo.toml et build.rs"] --> L["src/lib.rs"]
  L --> U["src/unix"]
  L --> N["src/new"]
  L --> F["src/fuchsia"]
  G["ctest/src"] --> T["libc-test/tests"]
  T --> L
```

## Trying it
The README gives no command, only the dependency to add to `Cargo.toml`:
```bash
libc = "0.2"
```

## Cost and gotchas
Free; the calling code remains `unsafe` and platform-dependent.
The real need is a Rust toolchain.

## What it is not
It is not a safe wrapper around the system.
For Windows, the README points to `windows-sys`.

## Alternatives
- `windows-sys`: for Windows bindings, absent here.

## For you
Skip it: you will pull it in as an indirect dependency if you compile Rust, without ever having to choose it.
