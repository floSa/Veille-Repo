# simple-login/browser-extension

> **Browser extension** that creates SimpleLogin email aliases, to protect your real address.

## The problem
Giving your real address to every site exposes you to spam and tracking.

## What it actually does
Creates aliases from a Vue popup or a context menu.
The background script, the content script and the popup go through `APIService.js` to reach the API.
Available for Chrome, Firefox and Edge.

## How it is wired
```mermaid
flowchart TD
  A["manifest.json"] --> B["background/index.js"]
  A --> C["content_script/input_tools.js"]
  A --> D["popup/popup.js"]
  B --> E["create-alias.js"]
  D --> F["Main.vue"]
  F --> G["APIService.js"]
```

## Trying it
```bash
npm install
npm run build
npm run build-zip
```

## Cost and gotchas
A SimpleLogin account is required. The freemium pricing is not described in the README.
A `NODE_OPTIONS=--openssl-legacy-provider` workaround may be needed.

## What it is not
It is not a mail server: without the service, the extension is useless.

## Alternatives
None named in the README.

## For you
Skip for professional watch, since it is a personal privacy tool and not a data topic.
