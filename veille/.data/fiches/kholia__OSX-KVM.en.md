# kholia/OSX-KVM

> **Scripts and notes** for running macOS in a QEMU/KVM virtual machine on Linux.

## The problem
Building or testing on macOS without Apple hardware is hard to set up.

## What it actually does
`fetch-macOS-v2.py` downloads the installer, `OpenCore-Boot.sh` starts the VM with the OpenCore bootloader.
Variants cover headless mode, libvirt and hardware passthrough.
Offered versions from High Sierra to Tahoe.

## How it is wired
```mermaid
flowchart TD
  F["fetch-macOS-v2.py"] --> B["OpenCore-Boot.sh"]
  K["kvm.conf"] --> B
  C["OpenCore/config.plist"] --> E["OpenCore.efi"]
  X["Kexts"] --> E
  B --> E
  B --> H["boot-macOS-headless.sh"]
  B --> L["macOS-libvirt-Catalina.xml"]
```

## Trying it
```bash
git clone --depth 1 --recursive https://github.com/kholia/OSX-KVM.git
./fetch-macOS-v2.py
qemu-img create -f qcow2 mac_hdd_ng.img 256G
./OpenCore-Boot.sh
```

## Cost and gotchas
VT-x or SVM CPU, AVX2 from Ventura onwards, QEMU 8.2.2 or later, fast disk.
No graphics acceleration or reliable sound. Compliance with Apple's EULA is for you to assess.

## What it is not
Not a replacement for a physical Mac.
Commercial support and the private repository are reserved for sponsors.

## Alternatives
not documented

## For you
Skip: useful for testing macOS software, but without GPU acceleration and legally uncertain for professional data use.
