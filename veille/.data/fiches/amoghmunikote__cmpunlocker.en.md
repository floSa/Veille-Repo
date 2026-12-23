# amoghmunikote/cmpunlocker

> **Linux script** that unlocks the NVIDIA CMP 170HX card, for those repurposing mining hardware.

## The problem
The CMP 170HX, a mining card, is restricted by its firmware and OTP configuration.
Its available memory and compute throughput are far below what the hardware allows.

## What it actually does
`install.sh` downloads the `open-gpu-kernel-modules` sources, applies patches and compiles the module.
The README announces 64 GB on 8 GB cards and 40 GB on 10 GB cards, full SM compute, PCIe Gen 2, ECC and VFIO passthrough.
A systemd service retrains the PCIe link. `remove.sh` uninstalls.

## How it is wired
```mermaid
flowchart TD
  IN["install.sh"] --> LB["common/lib.sh"]
  LB --> CS["common/constants.yaml"]
  IN --> BU["driver/build.sh"]
  BU --> PA["driver/patches"]
  IN --> SV["systemd/gen2.service"]
  SV --> RT["tools/retrain.sh"]
  VE["verify.sh"] --> BU
```

## Trying it
```bash
sudo ./install.sh
sudo ./install.sh --profile=8gb
sudo ./remove.sh --yes
```
Reboot after installation or uninstallation.

## Cost and gotchas
Requires a CMP 170HX, Linux x86-64, root, nvidia-open 610 or newer, the kernel headers and Python 3 at build time.
Secure Boot must be disabled (unsigned modules). Network access required at first installation.

## What it is not
Not a generic GPU unlock: only one card is targeted.
Neither supported nor warranted by NVIDIA; a driver or kernel update may force recompiling.
Long-term stability of the 64 GB is not documented.

## Alternatives
None named in the README.

## For you
Watch: lots of VRAM at a low price is of interest for local LLMs, but the setup is unofficial and needs to be proven before any purchase.
