# openresty/openresty

> **Nginx distribution** enriched with Lua and modules, for writing web services.

## The problem
Adding logic to Nginx and assembling compatible modules is painful.

## What it actually does
Assembles the Nginx core, LuaJIT, third-party modules and their dependencies, with patches.
Lets you script request processing in Lua.
Adds reading of resolvers from `resolv.conf`.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> CF["util/configure"]
  CF --> NG["patches nginx"]
  CF --> LJ["patches LuaJIT"]
  NG --> T["t/000-sanity.t"]
  DEMO["demo/Blog"] --> NG
```

## Trying it
```bash
sudo dnf install perl dos2unix mercurial
make
```

## Cost and gotchas
`make` reproduces the bundle archive; to install it, follow the official website. 2-clause BSD licence announced, not identified by GitHub.

## What it is not
Not a fork unrelated to Nginx: it embeds its core.
Resolution through `resolv.conf` does not exist on Windows.

## Alternatives
None named in the README.

## For you
Watch: a known base for a gateway in front of model services, useful if you accept writing Lua.
