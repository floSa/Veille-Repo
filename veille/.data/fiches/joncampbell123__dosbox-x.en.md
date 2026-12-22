# joncampbell123/dosbox-x

> DOS and Windows 9x PC emulator, for games, old software and preservation.

## The problem
DOS, Windows 3.x or 9x and PC-98 software no longer runs on current machines.

## What it actually does
A DOSBox fork geared toward accuracy, it emulates processors, peripherals and DOS. It adds graphical menus, save states, FAT32, printing, NE2000 networking and 3dfx. A release comes out every month.

## How it is wired
```mermaid
flowchart TD
  M["src/dosbox.cpp"] --> C["src/cpu"]
  M --> H["src/hardware"]
  M --> D["src/dos"]
  D --> B["src/builtin"]
  A["Makefile.am"] --> M
  T["tests"] --> D
```

## Trying it
No installation command in the README, which refers to the INSTALL page. Only command line option cited: `-securemode`.

## Cost and gotchas
Free. The emulator is not a safe sandbox: do not run it as administrator or on a sensitive system.

## What it is not
It is not a tool for containing suspicious software. Manual settings are sometimes necessary.

## Alternatives
- DOSBox: enough for common DOS games.

## For you
Skip: retro computing, unless you need to revive a very old business application.
