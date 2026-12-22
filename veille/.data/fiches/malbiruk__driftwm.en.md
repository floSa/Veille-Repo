# malbiruk/driftwm

> A Wayland **compositor** with an infinite canvas, where the screen is a camera, for Linux users.

## The problem
Window managers stack windows or cram them into fixed workspaces.

## What it actually does
Windows keep their size on a 2D canvas, with panning and zooming by trackpad, mouse, keyboard or touch. They snap into groups, the session is restored and an IPC lets you script it.

## How it is wired
```mermaid
flowchart TD
  BK["src/backend udev ou winit"] --> IN["src/input"]
  IN --> ACT["actions.rs"]
  CFG["src/config/toml.rs"] --> ACT
  ACT --> ST["state/mod.rs"]
  ST --> SN["layout/snap.rs"]
  ST --> R["src/render"]
  IPC["src/ipc"] --> ST
```

## Trying it
```bash
git clone https://github.com/malbiruk/driftwm.git
cd driftwm
make build
sudo make install
```

## Cost and gotchas
Requires Rust 1.88 or later and system libraries. Experimental software, largely written with an AI according to the author.

## What it is not
Neither a full desktop (bar, launcher, notifications to be added) nor a tiling or workspace-based manager.

## Alternatives
niri: a compositor from which implementation details are borrowed.
vxwm: a source of inspiration.

## For you
Skip it for data work: experimental desktop comfort, with no effect on pipelines or models.
