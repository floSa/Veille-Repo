# twbs/examples

> **Integration examples** for Bootstrap with bundlers and frameworks, for web developers.

## The problem
Wiring Bootstrap up with Sass, a bundler or Vue requires repetitive configuration. A working starter project saves that time.

## What it actually does
Each folder is a standalone example: CDN, Sass and JS, ESM with shim, colour modes, icon font, Parcel, Vite, Vue, Webpack, PurgeCSS. A script builds the previews published through Netlify.

## How it is wired
```mermaid
flowchart TD
  A["starter/index.html"] --> B["sass-js/package.json"]
  B --> C["sass-js-esm/scss/styles.scss"]
  C --> D["vite/vite.config.js"]
  C --> E["webpack/webpack.config.js"]
  D --> G["vue/src/js/App.vue"]
  J["scripts/build-preview.mjs"] --> K["netlify.toml"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. The main branch targets Bootstrap v6 alpha; for Bootstrap 5, use the `v5-dev` branch. The React example is temporarily missing.

## What it is not
It is not Bootstrap itself, nor a kit of business components. Being based on an alpha, these examples may change without notice.

## Alternatives
None cited in the README.

## For you
Skip unless you need a web skin for a prototype: these are front-end templates unrelated to data or ML.
