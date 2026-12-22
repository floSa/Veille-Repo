# khaosdoctor/dontquotetheai

> **Satirical page to send to people who paste AI answers without reading them.**

## The problem
Receiving generated walls of text that the sender obviously has not read.

## What it actually does
Static HTML in a gentle version, an angry version and a students page, translated.
CI scripts check the translations and regenerate SEO tags and images.
Published through Cloudflare.

## How it is wired
```mermaid
flowchart TD
  A["index.html"] --> S["styles.css"]
  B["angry/index.html"] --> S
  H["check-translations.mjs"] --> F["fr.html"]
  E["sync-hreflang.mjs"] --> A
  G["build-og-images.mjs"] --> A
  A --> W["wrangler.jsonc"]
```

## Trying it
```bash
python3 -m http.server
```

## Cost and gotchas
Free (MIT). The angry version is not one to send to a manager.
Many student pages are machine translated.

## What it is not
Not a criticism of using AI: the message is to reread before pasting.
It is not a detection tool.

## Alternatives
None named as a repository in the README.

## For you
Skip it as a repository: the link can be useful within a team, but there is nothing to integrate.
