# rustdesk/rustdesk

> **Remote desktop** written in Rust, with a self-hostable server, to keep control of your data.

## The problem
Remote control solutions route sessions through a vendor's server that you do not control.

## What it actually does
It establishes a peer session through a rendezvous or relay server, public or your own.
The session carries display, audio, keyboard and mouse, clipboard, files, terminal and port forwarding.
The interface is in Flutter (Sciter deprecated) on desktop and mobile.

## How it is wired
```mermaid
flowchart TD
  user(("User")) --> ui["Flutter UI"]
  ui --> core["core_main.rs"]
  core --> client["client.rs"]
  client --> relay{{"Rendezvous Relay"}}
  client --> conn["connection.rs"]
  server["server.rs"] --> conn
  server --> display["display_service.rs"]
```

## Trying it
```bash
git clone https://github.com/rustdesk/rustdesk
cd rustdesk
git submodule update --init --recursive
docker build -t "rustdesk-builder" .
```
Ready-to-use binaries are also offered.

## Cost and gotchas
Free. Compiling requires Rust, vcpkg and C++ libraries, or Docker. AGPL-3.0: a modified version offered as a service must be published.

## What it is not
The server is not in this repository. The build procedures in the README target the deprecated Sciter interface, not the Flutter version.

## Alternatives
No alternative repository named in the README.

## For you
An option to access a compute machine with a graphical interface without depending on a third party; if SSH is enough, useless.
