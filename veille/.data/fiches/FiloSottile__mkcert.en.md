# FiloSottile/mkcert

> **Creates locally trusted TLS certificates, for developers, with no configuration.**

## The problem
Self-signed certificates trigger trust errors in browsers and clients.
Managing your own authority by hand requires obscure commands.

## What it actually does
`mkcert -install` creates a local authority and adds it to the system, Firefox or Java trust stores.
It then produces certificates and keys for names, wildcards or IP addresses.
It also handles client certificates, ECDSA, PKCS#12, S/MIME and CSRs.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> C["cert.go"]
  M --> L["truststore_linux.go"]
  M --> D["truststore_darwin.go"]
  M --> W["truststore_windows.go"]
  M --> N["truststore_nss.go"]
  M --> J["truststore_java.go"]
```

## Trying it
```bash
brew install mkcert
mkcert -install
mkcert example.com "*.example.com" example.test localhost 127.0.0.1 ::1
```

## Cost and gotchas
The `rootCA-key.pem` file makes it possible to intercept the machine's secure traffic: never share it.
Node.js requires `NODE_EXTRA_CA_CERTS`, and mobile devices a manual CA installation.

## What it is not
For development only, not for production or end-user machines.
It does not configure your servers for you.

## Alternatives
No alternative named in the README.

## For you
Adopt it to expose a model API or demo interface over local HTTPS; the scope is stable despite no push since 2024.
