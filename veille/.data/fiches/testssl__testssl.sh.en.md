# testssl/testssl.sh

> Shell script that checks a server's TLS protocols, ciphers and vulnerabilities, for admins and DevOps.

## The problem
Finding out whether a server still accepts old protocols or weak ciphers takes many openssl commands.

## What it actually does
A single bash script tests any TLS or STARTTLS service on any port: protocols, ciphers, key exchange, certificates, known vulnerabilities. The output is readable, with CSV, JSON or HTML export. An openssl binary is bundled in bin.

## How it is wired
```mermaid
flowchart TD
  A["testssl.sh"] --> B["bin/openssl.Linux.x86_64"]
  A --> C["etc/Mozilla.pem"]
  A --> D["etc/client-simulation.txt"]
  A --> E["etc/cipher-mapping.txt"]
  A --> F["etc/tls_data.txt"]
```

## Trying it
```bash
git clone --depth 1 https://github.com/testssl/testssl.sh.git --branch 3.3dev
docker run --rm -it ghcr.io/testssl/testssl.sh <your_cmd_line>
```

## Cost and gotchas
Free. Requires bash 3.2 or later. The Dockerhub image stops working on 31 December 2026: use GHCR. GPL-2.0 license. The 3.3dev branch is still changing.

## What it is not
Not a web service: the author advises against exposing it that way. It audits a TLS configuration, it fixes nothing. Run it on your own servers.

## Alternatives
No alternative named in the README (third-party front-ends and plugins are listed).

## For you
Adopt: a one-line TLS check, no installation, useful for checking your model API's endpoint before going to production.
