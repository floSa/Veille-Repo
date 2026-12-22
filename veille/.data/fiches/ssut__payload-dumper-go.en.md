# ssut/payload-dumper-go

> **Extracts partitions from Android OTA updates**, for firmware developers and tinkerers.

## The problem
Android updates ship in a `payload.bin` that common tools cannot open.

## What it actually does
Extracts partitions in parallel from a `payload.bin` or a zip.
Handles incremental updates and verifies sha256 checksums.
Usable as a Go library.

## How it is wired
```mermaid
flowchart TD
  R["cmd/root.go"] --> IN["input.go"]
  IN --> HD["payload.go"]
  HD --> EX["extract.go"]
  EX --> DE["decompress.go"]
  EX --> BS["bspatch.go"]
  EX --> VY["verity.go"]
```

## Trying it
```bash
brew install payload-dumper-go
payload-dumper-go /path/to/payload.bin
payload-dumper-go -old base_images -o new_images incremental_ota.zip
```

## Cost and gotchas
`xz` must be installed, SSD recommended. `PUFFDIFF`, `ZUCCHINI` and `LZ4DIFF` operations are not supported.

## What it is not
Not a flashing or rooting tool: it only extracts images.

## Alternatives
None named in the README.

## For you
Skip unless you analyse Android firmware: outside the data and MLOps field.
