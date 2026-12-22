# H-M-H/Weylus

> **Turns a tablet** or phone into a graphics tablet and touchscreen through a browser.

## The problem
A dedicated graphics tablet is expensive while an ordinary tablet often sleeps in a drawer.

## What it actually does
Starts a web server; the tablet opens it in a browser, with no application.
Streams the screen in H.264 and sends stylus, touch and keyboard back over websocket.
On Linux, uinput adds pressure, tilt and multitouch.
Can serve as a second screen, with a virtual display or a dummy plug.

## How it is wired
```mermaid
flowchart TD
  M["src/main.rs"] --> W["src/web.rs"]
  W --> TS["ts/lib.ts (navigateur)"]
  TS --> WS["src/websocket.rs"]
  WS --> IN["src/input : uinput"]
  CAP["src/capturable"] --> V["src/video.rs"]
  V --> ENC["lib/encode_video.c"]
  V --> WS
```

## Trying it
```bash
sudo ufw allow 1701/tcp
sudo ufw allow 9001/tcp
weylus --help
```

## Cost and gotchas
No encryption by default: trusted network or TLS proxy.
The uinput group allows injecting input into the whole system; Wayland remains experimental.

## What it is not
Not a remote desktop that is safe over the Internet. Several functions are missing on Windows and macOS.

## Alternatives
None named in the README.

## For you
Skip: a clever drawing peripheral, no use for data or MLOps.
