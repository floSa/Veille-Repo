# TigerVNC/tigervnc

> **VNC servers and clients to remotely control a Unix or Windows desktop.**

## The problem
Using a graphical application on a remote machine calls for a smooth remote display.

## What it actually does
Provides the `vncviewer` viewer and servers: `Xvnc`, `x0vncserver`, `w0vncserver` (Wayland), `winvnc`.
All share the RFB protocol library.
Tight encoding is accelerated by libjpeg-turbo.

## How it is wired
```mermaid
flowchart TD
  I["vncviewer"] --> A["common/rfb"]
  E["unix/xserver Xvnc"] --> A
  G["w0vncserver"] --> A
  A --> B["common/rdr"]
  A --> C["common/network"]
  K["CMakeLists.txt"] --> E
```

## Trying it
No command documented in the README, apart from the `vncserver@.service` service.

## Cost and gotchas
Free under GPL-2.0. You must set a password with `vncpasswd` before VNC authentication.
`winvnc` is no longer maintained.

## What it is not
`x0vncserver` is considered inefficient by the project itself.
Securing the network remains your responsibility.

## Alternatives
No alternative named in the README.

## For you
Useful for getting a graphical desktop on a compute server when the notebook is not enough.
