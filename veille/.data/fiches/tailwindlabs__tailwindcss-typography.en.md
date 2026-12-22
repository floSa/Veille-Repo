# tailwindlabs/tailwindcss-typography

> **Official Tailwind plugin** that styles HTML you do not control, coming from Markdown or a CMS.

## The problem
Tailwind resets styles to zero: an article rendered from Markdown displays with no hierarchy or spacing. Writing these styles by hand for every tag is long.

## What it actually does
Adds `prose` classes with five sizes (`prose-sm` to `prose-2xl`) and five grey scales. Handles dark mode via `prose-invert`. Modifiers target each element (headings, links, images, code) and `not-prose` isolates a block. Colour themes are defined with CSS variables.

## How it is wired
```mermaid
flowchart TD
  STYLES["src/styles.js"] --> INDEX["src/index.js"]
  UTILS["src/utils.js"] --> INDEX
  INDEX --> TYPES["src/index.d.ts"]
  ITEST["src/index.test.js"] --> INDEX
  TWCFG["demo/tailwind.config.js"] --> INDEX
  TWCFG --> DARK["demo/pages/dark.js"]
  DARK --> MDX["demo/components/MarkdownSample.mdx"]
```

## Trying it
```bash
npm install -D @tailwindcss/typography
```
Then add `@plugin "@tailwindcss/typography";` after the Tailwind import in the main CSS.

## Cost and gotchas
Free. Configuration differs between Tailwind v3 (`tailwind.config.js`) and v4 (`@plugin`), and the order of stacked modifiers is reversed. It is impossible to nest a `prose` inside a `not-prose` block.

## What it is not
It is not a Markdown engine: it styles HTML, it does not produce it. It is useless without Tailwind. The built-in maximum width is surprising; `max-w-none` removes it.

## Alternatives
None named in the README.

## For you
Keep handy if you display reports or LLM output in Markdown in a Tailwind interface, otherwise irrelevant.
