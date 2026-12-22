# libevent/libevent

> **C library** for event loops and asynchronous network I/O, for systems developers.

## The problem
Handling thousands of connections means juggling epoll, kqueue, poll or select depending on the system.

## What it actually does
`event.c` picks a backend and manages events, signals and timers.
`bufferevent` provides buffered I/O, including with OpenSSL.
On top: HTTP, DNS, RPC and WebSocket.

## How it is wired
```mermaid
flowchart TD
  EV["event.c"] --> BK["epoll / kqueue / poll"]
  EV --> MH["minheap-internal.h"]
  BE["bufferevent_sock.c"] --> EV
  BE --> BU["buffer.c"]
  HT["http.c"] --> BE
  DN["evdns.c"] --> EV
  WS["ws.c"] --> HT
```

## Trying it
```bash
mkdir build && cd build
cmake ..
make
make verify
```

## Cost and gotchas
Free. CMake or Autoconf (deprecated since 2.2); `sudo` to install.

## What it is not
Not a server nor an application framework, and of no direct interest outside C/C++.

## Alternatives
No alternative named in the README.

## For you
Skip it, as you will meet it as a system dependency without having to program against it.
