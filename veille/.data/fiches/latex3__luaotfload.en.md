# latex3/luaotfload

> OpenType font loader for LuaTeX, adapted from ConTeXt, for LuaLaTeX users.

## The problem
LuaTeX does not load OpenType fonts by name and features on its own.

## What it actually does
Loads OpenType fonts with an extended query syntax, compatible with XeTeX. Indexes metadata in a database to load fonts by their real name. `luaotfload.sty` starts `main.lua`, which consults the database, resolves names, loads via ConTeXt's fontloader and can go through HarfBuzz. Loaded by default in LuaLaTeX.

## How it is wired

```mermaid
flowchart TD
  A["luaotfload.sty"] --> B["luaotfload-main.lua"]
  B --> C["luaotfload-database.lua"]
  B --> D["luaotfload-resolvers.lua"]
  D --> E["luaotfload-loaders.lua"]
  E --> F["fontloader-reference.lua"]
  E --> G["luaotfload-harf-plug.lua"]
```

## Trying it
```bash
l3build install
```

## Cost and gotchas
Free. Requires luatex 1.10 minimum (TeX Live 2019), luahbtex 1.11.2 for HarfBuzz. Other engine variants are not supported. GPL v2 license cited in the text, not identified by GitHub.

## What it is not
Not a font package or a high-level interface: for that, the README cites fontspec.

## Alternatives
- fontspec: a higher-level interface, cited in the README.

## For you
Ignore: LaTeX typography, unrelated to data or AI, unless you produce reports in LuaLaTeX.
