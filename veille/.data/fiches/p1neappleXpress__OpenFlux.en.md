# p1neappleXpress/OpenFlux

> TCP tunnel in Go routing traffic through third-party document and messaging services.

## The problem
Network study: passing a stream through repurposed application channels.
The author presents it as a research tool.

## What it actually does
A client (utun or SOCKS5) encapsulates packets, batched and compressed with zstd, into a transport (Yandex Docs, Volga, MAX, Cups, Mail.ru).
An exit node forwards them at L3 (Linux, root) or through a gVisor L4 proxy.
Optional AES-256-GCM encryption.

## How it is wired
```mermaid
flowchart TD
  main["main.go"] --> mgr["transport manager"]
  mgr --> ses["session.go"]
  ses --> codec["batched.go"]
  main --> socks["socks5.go"]
  ses --> exit["exit.go"]
  exit --> l3["l3.go"]
  exit --> l4["tunnel.go (gVisor)"]
```

## Trying it
```bash
go mod tidy
go build -o openflux .
./openflux --role=exit --mode=l4 --transport=yandex --url="YOUR_YANDEX_DOC_URL"
./openflux --role=client --inbound=socks5 --transport=yandex --url="YOUR_YANDEX_DOC_URL" --socks5=:1080
```

## Cost and gotchas
A VPS for the exit node, root for L3 mode with an iptables rule on RSTs. Without a key, traffic is not encrypted by the tool.
The transports depend on third-party services that can cut off access.

## What it is not
Not a guaranteed or audited VPN. Using it to bypass restrictions may break the law or platform terms.

## Alternatives
None named in the README.

## For you
Skip: hijacking third-party services is legally risky and outside your scope.
