# AsamK/signal-cli

> **Command line** for Signal, meant for servers that send alerts.

## The problem
Signal has no official interface for a server to send or receive messages.

## What it actually does
Registers or links an account, sends and receives messages.
A daemon mode exposes a JSON-RPC or D-Bus interface.
Relies on a modified libsignal-service-java taken from Signal-Android.
A sample client in Rust is provided.

## How it is wired
```mermaid
flowchart TD
  MAIN["Main.java"] --> CMD["commands"]
  CMD --> MAN["lib manager"]
  RPC["jsonrpc"] --> MAN
  DBUS["dbus"] --> MAN
  RUST["client Rust"] --> RPC
  MAN --> NAT["libsignal natif"]
```

## Trying it
```bash
signal-cli link
signal-cli -a ACCOUNT send -m "This is a message" RECIPIENT
signal-cli -a ACCOUNT receive
```

## Cost and gotchas
Java 25 or later for the JVM version, and a phone number to register, which unregisters the other client. You have to receive regularly, and versions more than three months old may stop working.

## What it is not
It is not an official Signal client. It is not a bulk-sending tool.

## Alternatives
No alternative named in the README.

## For you
Useful for receiving on your phone the alert from a training run or a pipeline, provided you accept frequent updating.
