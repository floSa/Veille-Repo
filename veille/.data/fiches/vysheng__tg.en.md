# vysheng/tg

> **A command-line Telegram client**, written in C, for terminal users.

## The problem
Sending or reading Telegram messages from a server or a script requires a client without a graphical interface.

## What it actually does
A readline interface with completion, messages, media, groups and encrypted chats.
Can be extended through Lua and Python bridges and can produce JSON.
`main.c` starts the network loop (`loop.c`), which talks to the server with the `tg-server.pub` key.

## How it is wired
```mermaid
flowchart TD
  main["main.c"] --> loop["loop.c"]
  key["tg-server.pub"] --> loop
  main --> iface["interface.c"]
  iface --> lua["lua-tg.c"]
  iface --> py["python-tg.c"]
  iface --> json["json-tg.c"]
```

## Trying it
```bash
git clone --recursive https://github.com/vysheng/tg.git && cd tg
./configure
make
bin/telegram-cli -k tg-server.pub
```

## Cost and gotchas
Requires a Telegram account and readline, OpenSSL, libconfig, Lua, Python and libjansson (some can be disabled).
Last push in 2024 and 1,187 open issues: current compatibility uncertain, old dependencies (Lua 5.2, libpython-dev).

## What it is not
It is neither a maintained client nor an official bot library.

## Alternatives
No alternative named in the README.

## For you
Skip: a project effectively abandoned; for notifications from a pipeline, the Telegram Bot API is safer.
