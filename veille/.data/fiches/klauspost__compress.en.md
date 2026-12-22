# klauspost/compress

> **Compression algorithms in Go**, optimised replacements for the standard library.

## The problem
Go's standard gzip, zip and flate packages limit the throughput of services that compress a lot.

## What it actually does
zstd in pure Go, S2, snappy, lzw, huff0 and FSE, Xpress decompression. The deflate, gzip, zip and zlib packages keep the same API: you just change the import, for about twice the standard speed. `gzhttp` compresses HTTP exchanges.

## How it is wired
```mermaid
flowchart TD
  http["gzhttp/compress.go"] --> gz["gzip/gzip.go"]
  http --> zenc["zstd/encoder.go"]
  gz --> fl["flate/deflate.go"]
  zenc --> huff["huff0/compress.go"]
  zenc --> fse["fse/compress.go"]
  cpu["internal/cpuinfo"] --> asm["zstd/seqdec_amd64.s"]
```

## Trying it
```bash
go get github.com/klauspost/compress@latest
```

## Cost and gotchas
Free; supports the current Go version and the two previous ones. Stateless mode almost always compresses worse.

## What it is not
Not usable outside Go. The gain in deflate decompression is small; the dictionary builder is experimental.

## Alternatives
- pierrec/lz4: multithreaded LZ4 compression.
- dsnet/compress: brotli decompression and bzip2 writing.
- cosnicolaou/pbzip2: multithreaded bzip2 decompression.

## For you
Watch it if you write Go services that move large volumes; in Python, you only benefit through the tools that embed it.
