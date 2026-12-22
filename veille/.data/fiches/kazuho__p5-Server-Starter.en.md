# kazuho/p5-Server-Starter

> **Perl superdaemon** that restarts a server without dropping connections, for administrators.

## The problem
Restarting a server drops the listening port and in-flight requests.

## What it actually does
`start_server` opens the TCP ports or Unix sockets and passes the descriptors to the launched server.
On SIGHUP, it starts a new instance and stops the old one only on success.
The server must handle SIGTERM cleanly.

## How it is wired
```mermaid
flowchart TD
  SS["script/start_server"] --> ST["lib/Server/Starter.pm"]
  ST --> GD["Starter/Guard.pm"]
  ST --> SRV["Serveur applicatif"]
  T1["t/01-starter.t"] --> SS
  BP["Build.PL"] --> ST
```

## Trying it
```bash
start_server --port=80 my_httpd
```

## Cost and gotchas
Requires Perl. The launched server must read the descriptors from an environment variable.

## What it is not
Not a full process manager or a web server.
Last push in 2023.

## Alternatives
- Net::Server::SS::PreFork: compatible Net::Server personality, cited by the README.

## For you
Skip it unless you have legacy Perl: your Python services more likely rely on their orchestrator for restarts.
