# hakwerk/labca

> **Internal certificate authority with ACME and a web interface, for private networks.**

## The problem
Internal applications end up with self-signed certificates, and users learn to ignore browser warnings.

## What it actually does
Installs Boulder, Let's Encrypt's ACME server, with a web management interface.
Clients such as certbot or dehydrated obtain and renew their certificates automatically.
The interface manages certificates, logs, backups and public pages for downloading the root.

## How it is wired
```mermaid
flowchart TD
  NG["nginx.conf"] --> MAIN["gui/main.go"]
  MAIN --> ACME["gui/acme.go"]
  MAIN --> CERT["gui/certificate.go"]
  PS["patch.sh"] --> PATCH["patches/ca_ca.patch"]
  RNW["renew"] --> CERT
  CTRL["control.sh"] --> MAIN
```

## Trying it
```bash
git clone https://github.com/hakwerk/labca.git
cd labca/build
export LABCA_FQDN=labca.example.com
docker compose up -d
```

## Cost and gotchas
Free. You need a local DNS name, not a bare IP, and the root must be installed on each machine. The root key must stay on the system since v25.02.

## What it is not
It is not a public authority and it does not run on Raspberry Pi. The author states use at your own risk.

## Alternatives
- step-ca: planned as a standalone version described in a separate README of the project.

## For you
Watch if you host internal ML services over HTTPS, otherwise useless.
