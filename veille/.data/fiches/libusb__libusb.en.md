# libusb/libusb

> Cross-platform **C library** for accessing USB devices from user space.

## The problem
Talking to a USB device otherwise requires a driver specific to each system.

## What it actually does
Based on the file tree: a common API, a system-independent core and Linux, macOS and Windows backends, with hot-plugging, examples, fuzzing and stress tests.

## How it is wired
```mermaid
flowchart TD
  API["libusb.h"] --> CO["core.c"]
  CO --> DE["descriptor.c"]
  CO --> IO["io.c"]
  CO --> LX["linux_usbfs.c"]
  CO --> DW["darwin_usb.c"]
  CO --> WW["windows_winusb.c"]
```

## Trying it
No documented command: the README contains only its title.

## Cost and gotchas
Free, under LGPL-2.1. C compiler required; device access rights depend on the system.

## What it is not
It is not a kernel driver nor a ready-to-use interface.

## Alternatives
None named in the README.

## For you
A low-level dependency, to consider only if you drive a USB sensor directly.
