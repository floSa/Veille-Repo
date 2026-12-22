# xemu-project/xemu

> An **original Xbox emulator** derived from QEMU, for players and enthusiasts.

## The problem
Running first-generation Xbox games without the console.

## What it actually does
According to the architecture, `hw/xbox` adds the console hardware on top of `target/i386`.
Display and menus go through `ui/console-gl.c` and `ui/xui`.
The rest of the tree is inherited from QEMU.

## How it is wired
```mermaid
flowchart TD
  CPU["target/i386"] --> XB["hw/xbox"]
  XB --> PER["hw/misc et hw/net"]
  XB --> GL["ui/console-gl.c"]
  GL --> XUI["ui/xui"]
  TS["tests/qtest"] --> XB
```

## Trying it
No command documented; the README points to xemu.app.

## Cost and gotchas
License to be checked; 946 open issues. The prerequisites (system files, games) are not documented here.

## What it is not
Not an emulator of later Xbox consoles.
The README contains only a link.

## Alternatives
No alternative named in the README.

## For you
Skip: game emulation, unrelated to your work.
