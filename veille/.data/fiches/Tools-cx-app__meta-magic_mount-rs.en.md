# Tools-cx-app/meta-magic_mount-rs

> KernelSU and APatch metamodule that applies Android modifications without touching the system partition.

## The problem
Modules on rooted Android need to modify system files. Doing it on the real partition is risky and hard to undo.

## What it actually does
A Rust binary reads `config.toml`, scans the modules then applies bind or magic mounts with SELinux support.
`.replace` and `.remove` markers replace or hide folders. Lua 5.4 hooks let you skip a module or add mounts.
A Vue web interface (WebUI) drives the configuration.

## How it is wired
```mermaid
flowchart TD
  SH["module/metamount.sh"] --> MAIN["src/main.rs"]
  TOML["module/config.toml"] --> CFG["framework/config/mod.rs"]
  MAIN --> CFG
  MAIN --> SCAN["framework/scanner.rs"]
  SCAN --> MNT["framework/mount"]
  MNT --> PLAT["platform ksu.rs et selinux.rs"]
  APP["webui/src/App.vue"] --> MAIN
```

## Trying it
```bash
export ANDROID_NDK_HOME=<path/to/ndk>
export ANDROID_NDK_ROOT=$ANDROID_NDK_HOME
cargo xtask build
```

## Cost and gotchas
A device rooted with KernelSU or APatch; building requires Rust nightly, Android NDK, cargo-ndk and Node.js. The old `custom` and `custom.lua` files are no longer read: they must be converted by hand.

## What it is not
Neither a rooting tool nor a module manager. The author announces a slower update pace because of studies, and the README is mostly in Chinese.

## Alternatives
No alternative named in the README.

## For you
Skip: this is rooted Android customisation, unrelated to data, AI or MLOps.
