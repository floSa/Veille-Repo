# razvandimescu/numa

> Portable **DNS resolver** in a single binary, with ad blocking and local service names.

## The problem
Blocking ads away from home, naming your development services and encrypting your queries otherwise require several tools.

## What it actually does
Serves classic DNS, DoT and DoH, with cache, blocklist, recursive resolution with DNSSEC or forwarding, and an ODoH mode. Gives `.numa` HTTPS names to local ports, discovers other instances via mDNS and exposes an API and a dashboard.

## How it is wired
```mermaid
flowchart TD
  A["udp_listener.rs"] --> B["ctx.rs"]
  C["doh.rs et dot.rs"] --> B
  B --> D["blocklist.rs"]
  B --> E["cache.rs"]
  B --> F["recursive.rs"]
  B --> G["forward.rs"]
  H["api.rs"] --> I["service_store.rs"]
```

## Trying it
```bash
docker run -d --name numa -p 127.0.0.1:5553:53/udp -p 127.0.0.1:5553:53/tcp \
  -p 127.0.0.1:5380:5380 ghcr.io/razvandimescu/numa
dig @127.0.0.1 -p 5553 example.com
docker exec numa numa token
```

## Cost and gotchas
Port 53 requires administrator rights and `install` changes the system DNS and adds a local certificate authority. By default, the network can query the resolver: rule `allow_from`.

## What it is not
No DHCP, no clustering, no synchronization between instances. The author says it is recent, and most of the code outside the parser was written with an AI and then reviewed. ODoH does not hide the connection that follows.

## Alternatives
- Pi-hole: mature, with a full web interface.
- AdGuard Home: mature, more encrypted upstream protocols.
- Unbound: proven recursive resolver.

## For you
Keep an eye on it: `.numa` HTTPS names simplify local service development, but your main DNS deserves a more proven tool.
