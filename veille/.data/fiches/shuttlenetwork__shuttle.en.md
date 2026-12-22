# shuttlenetwork/shuttle

> **Web proxy site with service workers, hosted on a Node.js server.**

## The problem
Accessing sites through a relay from the browser.
The README does not state the need.

## What it actually does
Serves EJS pages and registers an Ultraviolet or Dynamic service worker that relays requests.

## How it is wired
```mermaid
flowchart TD
  I["index.js"] --> L["views/layout.ejs"]
  L --> H["views/index.ejs"]
  L --> S["views/settings.ejs"]
  H --> U["uv.sw-handler.js"]
  S --> D["dynamic.config.js"]
  D --> W["dynamic.sw-handler.js"]
```

## Trying it
```bash
git clone https://github.com/shuttlenetwork/shuttle.git
cd shuttle
npm install
npm start
```

## Cost and gotchas
Free (GPL-3.0). Some hosts forbid proxies; the views include advertising.
No push for more than a year.

## What it is not
Not a VPN, nor a guarantee of anonymity.
The documentation is almost empty.

## Alternatives
- Shuttle Lite: the version the README recommends for hosts that ban proxies.

## For you
Skip: a poorly documented, inactive web proxy with no data or AI use.
