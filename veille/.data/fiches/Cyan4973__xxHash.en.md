# Cyan4973/xxHash

> Very fast, portable **non-cryptographic hash function**, with the xxhsum utility.

## The problem
MD5 or SHA1 are slow for deduplicating or verifying large volumes when no security is required.

## What it actually does
Computes 32, 64 or 128-bit hashes, in one shot or streaming.
`XXH3_64bits()` is the recommended choice; outputs are identical across platforms.
`xxhsum` generates and checks manifests and runs benchmarks.
A variant picks vector instructions at runtime on x86.

## How it is wired
```mermaid
flowchart TD
  user["Terminal user"] --> cli["cli/xxhsum.c"]
  cli --> api["xxhash.h"]
  lib["Library client"] --> api
  api --> xxh3["XXH3 engine"]
  xxh3 --> disp["xxh_x86dispatch.c"]
  cli --> bench["cli/xsum_bench.c"]
```

## Trying it
```bash
make
./xxhsum -H3 README.md
vcpkg install xxhash
```

## Cost and gotchas
Free. The library is 2-clause BSD, but `xxhsum` is GPLv2.
Enabling auto-vectorization can greatly slow down XXH32 and XXH64.

## What it is not
Not cryptographic: no signatures, no passwords, no resistance to an adversary.
Collisions remain possible, as with any fixed-size hash.

## Alternatives
The README compares City64, T1ha2 and Murmur3 without recommending a repository.

## For you
A good choice for cache keys or duplicate detection in a data pipeline; bindings in other languages are listed on xxhash.com.
