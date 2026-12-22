# adrienverge/openfortivpn

> Fortinet-compatible command-line VPN client, for Linux, macOS and BSD.

## The problem
Connecting to a Fortinet VPN without the proprietary client, especially on a Linux server.

## What it actually does
Authenticates to the gateway over TLS, then launches `pppd` and relays PPP traffic.
Configures routes and DNS, with options to disable them.
Handles certificates, smart cards, SAML and password entry via pinentry.

## How it is wired
```mermaid
flowchart TD
  CFG["config.c"] --> MAIN["main.c"]
  MAIN --> HTTP["http.c"]
  SAML["http_server.c"] --> HTTP
  MAIN --> TUN["tunnel.c"]
  TUN --> HDLC["hdlc.c"]
  TUN --> IO["io.c"]
  TUN --> IP["ipv4.c"]
```

## Trying it
```bash
man openfortivpn
openfortivpn vpn-gateway:8443 --username=foo
openfortivpn vpn-gateway:8443 --saml-login
```

## Cost and gotchas
Administrator rights required, and `ppp` installed. You need an account on the target gateway.
Granting `sudo` to untrusted users is risky because of `--pppd-plugin`.

## What it is not
Not a VPN server.
Some JavaScript SSO pages require an external browser to obtain the cookie.

## Alternatives
openfortivpn-webview complements the tool for web authentication, it does not replace it.

## For you
Useful if your company requires a Fortinet VPN to reach compute servers from Linux.
