# ddclient/ddclient

> **Perl client for dynamic DNS updates**, to host a service on a changing address.

## The problem
When the public IP address changes, the domain name points nowhere.

## What it actually does
Finds the IP (interface, router, website) then calls the DNS provider's API.
Runs as a daemon, through cron or at each network renewal.

## How it is wired
```mermaid
flowchart TD
  AG["autogen"] --> CA["configure.ac"]
  CA --> DI["ddclient.in"]
  SY["systemd service"] --> DI
  CR["cron.d"] --> DI
  PC["t/protocol_cloudflare.pl"] --> DI
  PC --> HT["Fake/HTTPD.pm"]
```

## Trying it
```bash
./autogen
./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var
make
sudo make install
```

## Cost and gotchas
Perl 5.10.1 and an account with a compatible provider. Version 4 moves the configuration file; a distribution package is simpler.

## What it is not
Not a DNS server nor a tunnel: it does not get around NAT.

## Alternatives
The README mentions alternatives, but their names do not appear in the excerpt.

## For you
Skip it at work, where the address is fixed or managed by the cloud; only useful for a home server.
