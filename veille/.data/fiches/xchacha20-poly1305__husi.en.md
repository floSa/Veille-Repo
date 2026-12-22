# xchacha20-poly1305/husi

> A cross-platform **proxy client** with a Compose interface, for Android and desktop.

## The problem
Configuring various proxy protocols by hand on several systems is tedious.

## What it actually does
A Kotlin interface driving a separate Go core over gRPC on desktop, with a daemon for TUN mode and plugins (hysteria2, juicity, mieru, shadowquic). Provides Linux, macOS, Windows and Android packages, including formats without root privileges.

## How it is wired
```mermaid
flowchart TD
  A["composeApp/src"] --> B["proto gRPC"]
  B --> C["libcore/daemonhost"]
  C --> D["libcore"]
  D --> E["plugin/api"]
  E --> F["plugin/hysteria2"]
  G["launcher/main.zig"] --> A
```

## Trying it
```bash
git clone https://github.com/xchacha20-poly1305/husi.git --depth=1
cd husi/
./run lib source
make core_desktop
make desktop
```

## Cost and gotchas
You must supply the proxy server yourself. Java 21 for desktop, demanding build (JDK, NDK, Zig, Go patches). GeoIP data subject to the MaxMind license.

## What it is not
Not a turnkey VPN; the author calls it unprofessional. Self-signed Windows signature.

## Alternatives
None cited in the README.

## For you
Skip: a personal networking tool, contributing nothing to data work.
