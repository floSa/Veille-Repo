# cloudwu/skynet

> **Actor framework** in C and Lua, widely used for game servers.

## The problem
Writing a concurrent server with many users is complex.

## What it actually does
A C core routes messages between services and handles sockets and timers.
Each service is an isolated Lua state; bootstrap, launch and gateway services are provided.
Cluster mode available.

## How it is wired
```mermaid
flowchart TD
  MAIN["skynet_main.c"] --> SRV["skynet_server.c"]
  SRV --> MQ["skynet_mq.c"]
  SRV --> SK["socket_server.c"]
  SRV --> SL["service_snlua.c"]
  SL --> LS["lualib/skynet.lua"]
  SL --> BS["bootstrap.lua"]
```

## Trying it
```bash
git clone https://github.com/cloudwu/skynet.git
cd skynet
make linux
./skynet examples/config
./3rd/lua/lua examples/client.lua
```

## Cost and gotchas
C compilation with autoconf; modified Lua 5.5.0. Wiki FAQ in Chinese.

## What it is not
Not a game engine.
Not a distributed computing tool for data.

## Alternatives
None named in the README.

## For you
Skip: a Lua game server, out of scope.
