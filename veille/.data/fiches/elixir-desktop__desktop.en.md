# elixir-desktop/desktop

> Elixir **library** for creating desktop and mobile applications with Phoenix LiveView.

## The problem
A Phoenix web application does not turn into a native application on its own.

## What it actually does
Routes windows, webview, menus and notifications to three backends: wxWidgets on desktop, a JSON bridge on mobile, the browser in headless mode. Selection is automatic.

## How it is wired
```mermaid
flowchart TD
  DX["lib/desktop.ex"] --> W["window.ex"]
  DX --> M["menu.ex"]
  W --> P["platform.ex"]
  M --> P
  P --> WX["backend/wx.ex"]
  P --> J["backend/json.ex"]
  P --> B["backend/browser.ex"]
```

## Trying it
```bash
mix desktop.check_toolchain
```

## Cost and gotchas
Elixir and Erlang/OTP required at the versions in `.tool-versions`; on mobile, you have to write the host application.

## What it is not
Does not replace a native framework and is only useful for Elixir projects.

## Alternatives
not documented

## For you
Skip it unless you work in Elixir, which is rare in data and MLOps.
