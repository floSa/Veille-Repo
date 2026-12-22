# p4gefau1t/trojan-go

> **Trojan proxy in Go, client and server, to get through filtered networks over TLS.**

## The problem
On a censored network, an ordinary proxy is detected and blocked. You need traffic that looks like normal TLS.

## What it actually does
Implements the Trojan protocol, compatible with the original, with multiplexing, WebSocket transport via CDN, local or remote routing, a second AEAD encryption layer and transport plugins. It can track usage and quotas in MySQL and exposes a gRPC API.

## How it is wired
```mermaid
flowchart TD
  main["main.go"] --> cfg["config/config.go"]
  cfg --> proxy["proxy/proxy.go"]
  proxy --> stack["proxy/stack.go"]
  stack --> trojan["tunnel/trojan"]
  trojan --> tls["tunnel/tls"]
  trojan --> ws["tunnel/websocket"]
  api["api/service/server.go"] --> mysql["statistic/mysql/mysql.go"]
```

## Trying it
```bash
sudo ./trojan-go -server -remote 127.0.0.1:80 -local 0.0.0.0:443 -key ./your_key.key -cert ./your_cert.crt -password your_password
./trojan-go -client -remote example.com:443 -local 127.0.0.1:1080 -password your_password
```

## Cost and gotchas
You need a server, a domain and a certificate. GPL-3.0. Last push in July 2024; the use of this kind of tool may be regulated depending on the country or employer.

## What it is not
Not a turnkey VPN nor a guarantee of anonymity. The extensions (mux, WebSocket) break compatibility with Trojan.

## Alternatives
- Trojan: the original protocol, cited by the README.
- V2Fly: a project cited in the acknowledgements.

## For you
Skip: unrelated to your job and barely maintained for more than two years.
