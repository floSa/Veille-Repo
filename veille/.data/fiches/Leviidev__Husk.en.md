# Leviidev/Husk

> iOS application that runs Android games and applications on an iPhone, by manual installation.

## The problem
An iPhone does not run APKs. Some Android games therefore remain out of reach for iOS users.

## What it actually does
A translation layer runs 64-bit Android code by simulating the C, Java, GL, Vulkan, audio and input libraries. For the rest, a full LineageOS runs under QEMU. PS4 packages are announced from iOS 17.4.

## How it is wired
```mermaid
flowchart TD
  A["src/app"] --> TL["src/translation-layer"]
  A --> TN["src/translation-layer-next"]
  A --> J["src/ios-jit"]
  TL --> JF["src/java-framework"]
  P["patches QEMU"] --> J
```

## Trying it
```sh
./scripts/ci_build.sh
./scripts/package_ipa.sh
```

## Cost and gotchas
iOS 15.5 minimum, installation via SideStore, AltStore or TrollStore, JIT often required. Building requires a Mac with Xcode and Rust.

## What it is not
It is not an App Store application. Game compatibility is not guaranteed.

## Alternatives
None named in the README as a substitute.

## For you
Skip: an emulation feat for mobile gaming, with no professional use for you.
