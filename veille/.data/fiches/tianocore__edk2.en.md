# tianocore/edk2

> Cross-platform UEFI and PI **firmware development environment**, for systems engineers.

## The problem
Writing UEFI-compliant firmware from scratch requires reimplementing initialization, drivers and boot protocols.

## What it actually does
Provides packages for the SEC, PEI and DXE phases, Arm platform drivers and storage security libraries (AHCI, NVMe, TCG Opal, TPM). Builds with several toolchains on Windows and Ubuntu, with OVMF and an emulator.

## How it is wired
```mermaid
flowchart TD
  SEC["SEC Entry Sec.c"] --> PEI["Platform PEI"]
  PEI --> DXE["Pilotes DXE"]
  DXE --> CONS["Chargeur OS ou application"]
  AHCI["Pilote sécurité AHCI"] --> PPI["Storage Security PPI"]
  NVME["Pilote sécurité NVMe"] --> PPI
  OPAL["TCG Opal"] --> CORE["TcgStorageCore.c"]
```

## Trying it
```bash
git clone https://github.com/tianocore/edk2.git
cd edk2
git submodule update --init
```

## Cost and gotchas
Free. The actual requirement is a C toolchain (VS, GCC or CLANG) in addition to Python. Main license BSD-2-Clause Plus Patent, with many components under other licenses. Do not clone with `--recursive`.

## What it is not
It is not firmware ready to flash on your PC. Contributions require a `Signed-off-by` signature.

## Alternatives
None named in the README.

## For you
Low-level firmware, very far from data and AI: only useful for understanding how a machine boots.
