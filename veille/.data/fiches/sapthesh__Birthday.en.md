# sapthesh/Birthday

> **Animated birthday web page to personalize with a first name.**

## The problem
Sending a birthday wish a bit more elaborate than a message.

## What it actually does
A single page plays a cake animation and music.
The first name is changed in `index.html`.

## How it is wired
```mermaid
flowchart TD
  A["index.html"] --> B["stylesheet.css"]
  A --> C["loading.css"]
  A --> D["effect.js"]
  E["cake.less"] --> B
  D --> F["hbd.mp3"]
  G["package.json"] --> A
```

## Trying it
```bash
git clone https://github.com/sapthesh/Birthday.git
cd Birthday
npm install
npm run server-node
```

## Cost and gotchas
Free (MIT).
The `python -m SimpleHTTPServer` command in the README is the Python 2 one.

## What it is not
Not an online generator.
No customization beyond the source code.

## Alternatives
None named in the README.

## For you
Skip: a party gadget with no technical interest for your profile.
