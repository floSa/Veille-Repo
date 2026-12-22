# ekzhang/bore

> **Minimal TCP tunnel in Rust** to expose a local port behind a NAT.

## The problem
Showing a local service to a colleague or receiving a webhook is blocked by NAT and firewall.

## What it actually does
`bore local` opens a public port on a server and relays each connection to the local port.
You can use the public `bore.pub` instance or run your own `bore server`.
An optional secret authenticates the client through an HMAC challenge.
The author announces about 400 lines of asynchronous Rust.

## How it is wired
```mermaid
flowchart TD
  main["src/main.rs"] --> cli["src/client.rs"]
  main --> srv["src/server.rs"]
  cli --> shared["src/shared.rs"]
  srv --> shared
  cli --> auth["src/auth.rs"]
  srv --> auth
```

## Trying it
```bash
cargo install bore-cli
bore local 8000 --to bore.pub
bore server --secret my_secret_string
```

## Cost and gotchas
Free; binaries, Homebrew and a Docker image save you from installing Rust. Control port 7835.
The secret is only used for the handshake: traffic is not encrypted by default.

## What it is not
Not a VPN or an HTTPS proxy: raw TCP, with no TLS or domain name.
Exposing a notebook or a database on `bore.pub` makes it reachable by anyone who finds the port.

## Alternatives
- localtunnel: cited as comparable, oriented to web exposure.
- ngrok: cited as comparable, a more complete hosted service.

## For you
Keep it handy: convenient for exposing a model demo or a webhook in a few seconds, provided the application protects its own data.
