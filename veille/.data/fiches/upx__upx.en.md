# upx/upx

> **Executable compressor** to shrink programs and libraries for distribution.

## The problem
Large binaries cost disk space, download time and network load time.

## What it actually does
Compresses executables, typically by 50 to 70%, for several formats including Windows and Linux.
The resulting file stays self-contained: a stub decompresses it at launch.
It can also decompress, test and list processed files.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> UT["src/util"]
  FL["src/filter"] --> CP["src/compress"]
  UT --> CP
  CP --> ST["src/stub"]
  CO["src/console"] --> UT
  TS["misc/testsuite"] --> CM
```

## Trying it
```bash
upx program.exe
upx --best program.exe
upx --brute program.exe
upx --help
```

## Cost and gotchas
Free, GPL with exceptions for compressed binaries. UPX inherits the security context: only process trusted files. Some antivirus products are suspicious of packed binaries.

## What it is not
Neither protection nor encryption: the authors refuse to add any.
Does not reduce the memory a program uses.

## Alternatives
No alternative named in the README.

## For you
Skip for data and MLOps, since the weight of your deliverables comes mostly from images and models, which UPX does not handle usefully.
