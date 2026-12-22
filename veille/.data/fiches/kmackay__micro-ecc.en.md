# kmackay/micro-ecc

> **C library** for ECDH and ECDSA, compact, for 8, 32 and 64-bit microcontrollers.

## The problem
Conventional cryptography libraries are too big for a small microcontroller.
Dynamic allocation is often unavailable there.

## What it actually does
`uECC.c` implements key exchange and signing on elliptic curves, behind `uECC.h`.
Five curves: secp160r1, secp192r1, secp224r1, secp256r1 and secp256k1.
Optional assembly for AVR, ARM and Thumb; no dynamic allocation; announced resistance to known side-channel attacks.

## How it is wired
```mermaid
flowchart TD
  h["uECC.h"] --> c["uECC.c"]
  c --> curves["curve-specific.inc"]
  c --> plat["platform-specific.inc"]
  plat --> arm["asm_arm.inc"]
  plat --> avr["asm_avr.inc"]
  test["test/test_ecdsa.c"] --> h
```

## Trying it
No documented command: you copy the uECC files into your project and include `uECC.h`, or go through the Arduino library manager.

## Cost and gotchas
BSD-2-Clause licence, free. C compiler with `stdint.h`; on Thumb-1, `-fomit-frame-pointer`; on AVR, optimisations mandatory.
Build options are passed when building `uECC.c`, not in the calling code.

## What it is not
It is not a TLS stack nor a key manager.
Uncompressed public keys are without the `0x04` prefix, which is surprising at integration time.

## Alternatives
No alternative named in the README.

## For you
Useful in embedded work, but for data or MLOps a common cryptography library is enough, so skip.
