# libimobiledevice/libimobiledevice

> **Cross-platform C library that speaks the native protocols of iOS devices.**

## The problem
Without Apple tools, Linux can neither back up an iPhone nor read its files or logs.

## What it actually does
No jailbreak or proprietary library: file access, backup and restore, app management, system log, diagnostics, screenshots. Ships command-line tools and Python bindings in Cython.

## How it is wired
```mermaid
flowchart TD
  tools["tools/"] --> idev["src/idevice.c"]
  cy["cython/imobiledevice.pyx"] --> idev
  idev --> lock["src/lockdown.c"]
  lock --> afc["src/afc.c"]
  lock --> bak["src/mobilebackup2.c"]
  afc --> plist["property_list_service.c"]
  plist --> svc["src/service.c"]
```

## Trying it
```bash
git clone https://github.com/libimobiledevice/libimobiledevice.git
cd libimobiledevice
./autogen.sh
make
sudo make install
```

## Cost and gotchas
Several dependencies to install, including libtatsu to build yourself, and usbmuxd. LGPL-2.1. Some functions require the developer image to be mounted. 850 open issues.

## What it is not
Not an official Apple tool, and the API is not documented: the README points to the utilities' code.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you need to extract data from a fleet of iOS devices from Linux, a rare case in data or MLOps.
