# microsoft/windows-rs

> Microsoft's official **Rust crates** for calling Windows APIs, from COM to the UI.

## The problem
Calling Win32, WinRT or COM from Rust forces you to write risky declarations by hand.
Handling Windows errors and strings also requires repetitive code.

## What it actually does
Targeted crates cover registry, services, thread pool, windows, 2D, text and WebView2.
`windows` and `windows-sys` provide pre-generated bindings, enabled by features.
`windows-bindgen` generates project-specific bindings from metadata.
The `.rdl` metadata (Win32, WinRT, WDK) feeds the repository's generators.

## How it is wired
```mermaid
flowchart TD
  W32["metadata/win32"] --> RDL["metadata/metadata.rdl"]
  WRT["metadata/winrt"] --> RDL
  WDK["metadata/wdk"] --> RDL
  RDL --> T["crates/tools"]
  T --> L["crates/libs"]
  L --> S["crates/samples"]
  L --> TE["crates/tests"]
```

## Trying it
No command documented in this README: each crate has its own, with its setup and an example.

## Cost and gotchas
Free; you need a Rust toolchain and a Windows target. The full bindings require choosing the features.
The `windows-implement` and `windows-interface` crates are not to be used directly.

## What it is not
Not a portable framework: everything targets Windows.
`windows-sys` is raw, with no safe wrapper around the calls.

## Alternatives
No external alternative named in the README.

## For you
Ignore unless you have to ship a native Windows tool in Rust, which falls outside usual data and MLOps work.
