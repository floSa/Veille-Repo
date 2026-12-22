# unkyulee/micro-journal

> Build-it-yourself project: a distraction-free digital typewriter.

## The problem
Writing on a computer exposes you to notifications and tabs. The author wants a device that is only for writing.

## What it actually does
The repository documents several hardware revisions (Raspberry Pi, ESP32, phone, e-ink screen) with STL files, assembly guides and QMK Vial keyboard firmware. A shared folder gathers keyboard boards and Google Drive sync.

## How it is wired
```mermaid
flowchart TD
  R["readme.md"] --> R6["rev.6/6.0"]
  R --> R2["rev.2/2.1"]
  R --> R8["rev.8/8.0/build.md"]
  R6 --> K7["rev.7 keyboard.json"]
  S["shared/readme.md"] --> K48["shared/keyboard-48"]
  S --> SYNC["GoogleDriveSync/sync.js"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
The files are free, but parts, 3D printing and soldering are your expense; made-to-order builds are sold. Read the licence before reuse.

## What it is not
It is neither a finished product nor writing software to install. The revisions are separate experiments, not successive versions.

## Alternatives
None named in the README.

## For you
Skip for data work; interesting only as an electronics hobby.
