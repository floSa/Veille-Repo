# BeaconCMS/beacon

> **A CMS built into Phoenix LiveView, for Elixir teams that care about SEO.**

## The problem
Content-rich pages load slowly and hurt search ranking.

## What it actually does
Stores pages, layouts and components in the database.
Compiles them at runtime and serves them through LiveView with a render cache.
Generates the Tailwind CSS, handles media, GraphQL and SEO metadata.
Administration is a separate project, beacon_live_admin.

## How it is wired
```mermaid
flowchart TD
  C["lib/beacon/content.ex"] --> P["template/parser.ex"]
  P --> R["runtime_renderer.ex"]
  R --> K["page_render_cache.ex"]
  R --> L["web/live/page_live.ex"]
  RT["router.ex"] --> L
  CSS["runtime_css.ex"] --> L
```

## Trying it
```bash
mix archive.install hex phx_new && mix archive.install hex igniter_new
mix igniter.new my_app --install beacon,beacon_live_admin --with phx.new --beacon.site my_site
mix setup
mix phx.server
```

## Cost and gotchas
Requires Elixir, Phoenix and a database.
Incomplete features and breaking changes expected before v1.0.

## What it is not
It is not a turnkey CMS outside Elixir.
The visual page builder is in its early days.

## Alternatives
None named in the README.

## For you
Skip it: it requires an Elixir ecosystem, and a CMS does not touch your data topics.
