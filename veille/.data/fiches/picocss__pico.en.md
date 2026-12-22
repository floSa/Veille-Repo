# picocss/pico

> **Minimal CSS framework** styling semantic HTML, for small sites without utility classes.

## The problem
Raw HTML is hard to read, and big CSS frameworks weigh down a small page.

## What it actually does
Styles HTML elements by default, in light or dark mode, with a classless version.
SCSS sources are compiled by PostCSS into theme variants, regular and minified.

## How it is wired
```mermaid
flowchart TD
  E["scss/pico.scss"] --> S["scss/_settings.scss"]
  E --> T["scss/themes"]
  E --> C["scss/components"]
  B["scripts/build-themes.js"] --> P["postcss.config.js"]
  P --> CSS["css/pico.css"]
  CSS --> MIN["css/pico.min.css"]
```

## Trying it
```bash
npm install @picocss/pico
```

## Cost and gotchas
Free, MIT, but the name and logo are not. No more fixes: 2.1.1 is the last release.

## What it is not
Not a maintained project: repositories archived.
No utility classes; large projects require SCSS.

## Alternatives
Community forks are mentioned, without names.

## For you
Skip it for a new project, since it is archived; the CDN link remains handy for dressing up a throwaway HTML report.
