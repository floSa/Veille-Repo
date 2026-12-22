# sonic-net/sonic-buildimage

> Builds the images of the SONiC network system for switches, by ASIC family.

## The problem
An open network system for switches has to be assembled for each chip, with its drivers and services.

## What it actually does
The Makefile produces an ONIE or Aboot installer and the service Docker images (key-value store, routing, switch state), for Broadcom, Mellanox, Marvell, virtual switch and others. An SBOM is available as an option.

## How it is wired
```mermaid
flowchart TD
  RT["SONiC Runtime"] --> HM["health_checker/manager.py"]
  HM --> SVC["service_checker.py"]
  HM --> BASE["health_checker.py"]
  PLAT["sonic_platform/common.py"] --> DEV["device_info.py"]
  TH["thermal_manager.py"] --> PLAT
  BGP["managers_allow_list.py"] --> RT
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/sonic-net/sonic-buildimage.git
sudo modprobe overlay
cd sonic-buildimage
make configure PLATFORM=[ASIC_VENDOR]
make SONIC_BUILD_JOBS=4 all
```

## Cost and gotchas
About 300 GB of disk, KVM, and roughly 28 GB of RAM for four jobs; the build takes hours. Do not run `make` as root.

## What it is not
It is not software for an ordinary server: you need a compatible switch or the virtual platform.

## Alternatives
None named in the README.

## For you
Skip, unless you have a data centre network role: high build cost with no use in data.
