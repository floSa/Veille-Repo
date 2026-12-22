# aditya-shri/VPN

> Container deploying a Shadowsocks server with the V2Ray plugin for personal use.

## The problem
Setting up your own encrypted proxy requires configuring server, TLS and clients.
This repository packages it in a Dockerfile.

## What it actually does
Generates the configuration from the Domain, Password and PORT variables, behind nginx.
Exposes /qr and /ss pages to configure clients.
Provides for deployment on Heroku or any Docker server.

## How it is wired
```mermaid
flowchart TD
  HY["heroku.yml"] --> DF["Dockerfile"]
  DF --> EP["entrypoint.sh"]
  EP --> NG["conf/nginx_ss.conf"]
  EP --> SS["shadowsocks-libev_config.json"]
  V2["v2"] --> SS
  NG --> SS
```

## Trying it
```bash
ss-local -c "config file location on your system"
```

## Cost and gotchas
A Heroku account or server at your expense. The README warns that the application may be banned on Heroku.
The /qr and /ss pages give the credentials to whoever knows the domain, unless there is undocumented protection.

## What it is not
Not a full VPN: a proxy, and clients have to route the traffic themselves.

## Alternatives
None named in the README apart from the components used.

## For you
Skip it: old, potentially exposing its secrets, and unrelated to data.
