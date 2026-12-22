# bjdgyc/anylink

> Enterprise SSL VPN server compatible with AnyConnect and OpenConnect, with an administration console.

## The problem
Giving remote access to the internal network with user management requires infrastructure.

## What it actually does
TLS and DTLS tunnels, tun or macvtap modes, groups, policies, TOTP, LDAP, RADIUS.
Activity auditing and bandwidth limiting.
sqlite3, MySQL, PostgreSQL or MSSQL database.

## How it is wired
```mermaid
flowchart TD
  M["server/main.go"] --> A["admin/server.go"]
  M --> H["handler/server.go"]
  A --> DB["dbdata"]
  H --> DB
  H --> L["link_cstp, link_dtls, link_tun"]
  L --> S["sessdata"]
```

## Trying it
```bash
docker pull bjdgyc/anylink:latest
docker run -itd --name anylink --privileged -p 443:443 -p 8800:8800 -p 443:443/udp --restart=always bjdgyc/anylink
```

## Cost and gotchas
Change the default admin / 123456 account. TLS certificate required in production; iptables and tun needed. Documentation in Chinese.

## What it is not
Neither a security audit nor guaranteed support.

## Alternatives
- RemLink: version presented as an improved AnyLink.
- ocserv: cited inspiration for the protocol.

## For you
Watch it if a team needs remote access to compute servers, after a security review.
