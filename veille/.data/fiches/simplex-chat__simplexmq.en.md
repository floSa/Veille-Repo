# simplex-chat/simplexmq

> **Message broker with one-way queues**, the foundation of SimpleX Chat's relay servers.

## The problem
A conventional messenger relies on identifiers that make it possible to link correspondents.

## What it actually does
An SMP server manages one-way queues; an agent composes duplex connections across several servers.
The repo also provides the Haskell client library and an XFTP file server.
Persistence is in memory, with an optional queue log.

## How it is wired
```mermaid
flowchart TD
  Apps["Applications"] --> Client["SMP Client Library"]
  Client --> Agent["SMP Agent"]
  Agent --> SMP["SMP Server"]
  Agent --> XFTP["XFTP Server"]
  SMP --> QS["Queue Store"]
  SMP --> MS["Message Store"]
  XFTP --> FS["stockage de fichiers"]
```

## Trying it
```bash
mkdir -p $HOME/simplex/{xftp,smp}/{config,logs} && mkdir -p $HOME/simplex/xftp/files
docker run -d -e "ADDR=your_ip_or_domain" -p 5223:5223 -v $HOME/simplex/smp/config:/etc/opt/simplex:z -v $HOME/simplex/smp/logs:/var/opt/simplex:z simplexchat/smp-server:latest
```

## Cost and gotchas
Hosting is on you. Remove the private key of the CA certificate from the server.
With a SIGTERM shutdown, undelivered messages are not saved, according to the README.

## What it is not
It is not a broker for data pipelines in the manner of a conventional application queue.
It is not the messaging application itself.

## Alternatives
None named as a replacement; Redis is only cited as inspiration for the protocol.

## For you
Skip, since its purpose is private messaging and not data exchange between ML services.
