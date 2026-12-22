# libssh2/libssh2

> Client-side **C library** for the SSH2 protocol, for application developers.

## The problem
Implementing SSH, SCP or SFTP yourself is complex and risky.

## What it actually does
Based on the code, it handles key negotiation, authentication, channels, SCP and SFTP.
Packets are encrypted by an OpenSSL, mbedTLS or WinCNG backend.
The license is revised BSD.

## How it is wired
```mermaid
flowchart TD
  H["include/libssh2.h"] --> S["src/session.c"]
  S --> K["src/kex.c"]
  K --> T["src/transport.c"]
  S --> A["src/userauth.c"]
  S --> C["src/channel.c"]
  C --> F["src/sftp.c"]
  T --> O["src/openssl.c"]
```

## Trying it
No documented command in the README, which points to the autotools and CMake guides.

## Cost and gotchas
Free; a C compiler and a crypto library are needed. The README does not explain usage.

## What it is not
Not an SSH server nor a command-line tool: a library to integrate.

## Alternatives
No alternative repository named in the README.

## For you
An indirect building block of your transfer tools; follow it for its security fixes rather than use it directly, Python having its own wrappers.
