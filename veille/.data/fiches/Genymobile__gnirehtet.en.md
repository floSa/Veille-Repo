# Genymobile/gnirehtet

> **Shares a computer's Internet connection with an Android device over adb, without root.**

## The problem
An Android device with no usable network cannot benefit from the connection of the computer it is plugged into, at least not without root rights.

## What it actually does
A VPN service on the device sends IP packets to a relay on the computer, through an adb tunnel.
The relay, in Rust or Java, routes them to real TCP and UDP connections over IPv4.
No interface: everything is driven from the command line, with an `autorun` mode for all devices.

## How it is wired
```mermaid
flowchart TD
  act["GnirehtetActivity.java"] --> svc["GnirehtetService.java"]
  svc --> fwd["Forwarder.java"]
  fwd --> tun["PersistentRelayTunnel.java"]
  tun --> rsrv["tunnel_server.rs"]
  rsrv --> rrout["router.rs"]
  rrout --> rtcp["tcp_connection.rs"]
  rrout --> rudp["udp_connection.rs"]
```

## Trying it
```bash
brew install gnirehtet
./gnirehtet run
./gnirehtet autorun
```

## Cost and gotchas
Free. You need adb, USB debugging enabled and Android 5.0 at least; the Java version requires Java 8.
The macOS archive is an old version.

## What it is not
Not an actively followed project: the README says it is no longer actively maintained, apart from major blockers.
No IPv6.

## Alternatives
No alternative named in the README.

## For you
Skip for data or MLOps: it is an Android connectivity utility, useful only if you test an app on a device with no network.
