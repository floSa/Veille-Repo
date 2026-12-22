# francoismichel/ssh3

> Experimental **remote shell** over HTTP/3, born from research, with OpenID Connect authentication.

## The problem
Opening an SSH session takes several round trips, and an exposed server is quickly spotted by scans.

## What it actually does
Uses QUIC and TLS 1.3, with three round trips at session opening instead of 5 to 7.
Authenticates by password, public key or OpenID Connect.
Forwards TCP and UDP, handles proxy jump and the SSH agent.
Hides the server behind a secret URL.

## How it is wired
```mermaid
flowchart TD
  CLI["cmd/ssh3/main.go"] --> CL["client/client.go"]
  CL --> SRV["server.go"]
  SRV --> AUTH["server_auth/handlers.go"]
  AUTH --> OIDC["openid_connect.go"]
  SRV --> CONV["conversation.go"]
  CONV --> CHAN["channel.go"]
```

## Trying it
```bash
go install github.com/francoismichel/ssh3/cmd/...@latest
```

## Cost and gotchas
You need an X.509 certificate, and root rights to open sessions for other users. No daemon is provided. The authors advise against production use and the name is due to change. Last push in September 2024.

## What it is not
It is not a validated replacement for OpenSSH: no in-depth cryptographic review. Faster to connect, not in throughput.

## Alternatives
No repository named with its path in the README, which compares itself to OpenSSH.

## For you
Skip it for now: unaudited and not very active, so unfit for access to compute servers.
