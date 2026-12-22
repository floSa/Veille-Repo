# X11Libre/xserver

> **X11 display server** maintained by a community, for Linux, BSD and other systems.

## The problem
X11 users want fixes and changes that X.Org has not released.

## What it actually does
X server derived from X.Org with TearFree by default, support for old and recent Nvidia drivers, the Xnamespace extension to isolate clients, seat management through seatd.

## How it is wired
```mermaid
flowchart TD
  C["client X11"] --> O["client.c"]
  O --> D["dispatch.c"]
  D --> W["window.c"]
  D --> X["xiquerydevice.c"]
  D --> G["glxcmds.c"]
  G --> R["render.c"]
  P["present.c"] --> M["modesetting driver.c"]
```

## Trying it
```bash
meson setup <prefix> build <meson_options>
ninja -C build install
```

## Cost and gotchas
The simplest route is the distribution package, if there is one. Compiling also requires graphics and input drivers.

## What it is not
Not a Wayland compositor nor a desktop environment.

## Alternatives
No alternative is named in the README apart from X.Org, from which it derives.

## For you
Skip it: a system component, only to be touched if your machine depends on X11 and an old Nvidia driver.
