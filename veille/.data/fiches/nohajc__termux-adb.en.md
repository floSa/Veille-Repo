# nohajc/termux-adb

> **adb and fastboot in Termux** without root, to debug one Android from another.

## The problem
Termux's adb packages only see USB devices on a rooted phone.

## What it actually does
The binaries are modified to query `termux-usb`, which provides a descriptor after the user agrees.
A Unix socket passes this descriptor to the parent process.
The commands are used like the originals and several devices are handled.

## How it is wired
```mermaid
flowchart TD
  INS["install.sh"] --> APT["dépôt apt termux-adb"]
  APT --> TADB["termux-adb"]
  APT --> TFB["termux-fastboot"]
  TADB --> TUSB["termux-usb"]
  TFB --> TUSB
```

## Trying it
```bash
curl -s https://raw.githubusercontent.com/nohajc/termux-adb/master/install.sh | bash
pkg upgrade
```

## Cost and gotchas
Free; Termux and Termux:API come from F-Droid. USB cable or OTG adapter.
`termux-fastboot` is slow, and the installation runs a remote script in a shell.

## What it is not
It is not the full `android-tools` suite.
It is not a way to access a device without debugging authorisation.

## Alternatives
- Termux's `android-tools` package: more tools, but root required.

## For you
Skip it unless you do Android development on the go, since nothing touches data.
