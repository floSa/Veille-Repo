# tmux/tmux

> **A terminal multiplexer that keeps sessions alive after disconnection.**

## The problem
A dropped SSH connection kills a training run or script launched in the foreground.
Managing several remote terminals quickly gets confusing.

## What it actually does
It creates and controls several terminals from a single screen.
You detach the session, it keeps running in the background, then you reattach it.
It works on Linux, macOS, the BSDs and Solaris.

## How it is wired
```mermaid
flowchart TD
  C["client.c"] --> S["serveur tmux"]
  S --> SE["session.c"]
  S --> W["window.c"]
  W --> L["layout.c"]
  SE --> T["tty.c"]
  S --> CMD["cmd.c"]
```

## Trying it
```bash
git clone https://github.com/tmux/tmux.git
cd tmux
sh autogen.sh
./configure && make
sudo make install
```

## Cost and gotchas
Free. Building requires libevent 2, ncurses, a C compiler, make, pkg-config and yacc.

## What it is not
Not a terminal emulator: it runs inside a terminal.
It does not survive a machine reboot.

## Alternatives
None named in the README.

## For you
Adopt it: on a remote GPU server, it prevents losing long-running work at the first network drop.
