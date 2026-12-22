# cloudflare/lua-resty-cookie

> **Lua library** that reads and writes HTTP cookies in Nginx with ngx_lua.

## The problem
Nginx does not directly offer a convenient way to read the Cookie header in Lua.

## What it actually does
Reads one cookie or all cookies of a request, and measures the header size.
Writes `Set-Cookie` headers with domain, path, expiry, SameSite, secure and httponly.
Everything lives in `lib/resty/cookie.lua`, tested by `t/sanity.t`.

## How it is wired
```mermaid
flowchart TD
  nginx["Nginx + ngx_lua"] --> lib["lib/resty/cookie.lua"]
  mk["Makefile"] --> t["t/sanity.t"]
  r1["rockspecs 0.1.0-2"] --> lib
  t --> lib
  rd["README.md"] --> lib
```

## Trying it
```bash
# dans nginx.conf, bloc http
# lua_package_path "/path/to/lua-resty-cookie/lib/?.lua;;";
# puis en Lua : local ck = require "resty.cookie"
```

## Cost and gotchas
Nginx compiled with ngx_lua. Archived repository, last push in 2023.
The README mentions a BSD license, not recognized by the catalog.

## What it is not
Not a session manager or a cookie signer.
No more fixes to expect.

## Alternatives
None named in the README.

## For you
Skip it: archived repository; only pick it up if you maintain an Nginx with Lua yourself.
