# Mbed-TLS/mbedtls

> **A compact C library for TLS, DTLS and X.509**, for embedded systems.

## The problem
A constrained device needs encrypted channels without the size of a server TLS stack.

## What it actually does
Handles TLS and DTLS handshakes, certificates, session keys and caching.
Cryptography comes from the TF-PSA-Crypto submodule (PSA API).
The build produces three libraries and is configured through header files or `scripts/config.py`.

## How it is wired
```mermaid
flowchart TD
  app["programs/ssl/ssl_client2.c"] --> tls["library/ssl_tls.c"]
  tls --> t13["ssl_tls13_client.c"]
  tls --> rec["ssl_msg.c"]
  t13 --> keys["ssl_tls13_keys.c"]
  keys --> psa["TF-PSA-Crypto"]
  rec --> net["net_sockets.c"]
  tls --> x509["x509_crt.c"]
```

## Trying it
```bash
git submodule update --init --recursive
cmake /path/to/mbedtls_source
cmake --build .
ctest
```

## Cost and gotchas
Free; dual Apache-2.0 or GPL-2.0-or-later license according to the README. Required tools: CMake 3.20.2, C99, and for the development branch Python and Perl.

## What it is not
It is not a TLS server or proxy; the example programs are not ready for a real application.

## Alternatives
No alternative named in the README.

## For you
Skip it: useful for embedded software, while Python already covers your TLS needs.
