# m-lab/mlab-speedtest

> **Code of the site** speed.measurementlab.net, Measurement Lab's internet speed test.

## The problem
Measuring speed with results fed into research requires a web interface accessible to everyone.

## What it actually does
Static site: `app.js` drives the measurement, `gauge.js` displays the gauge.
`.po` translations converted to JSON at build time, language chosen by parameter, storage or browser.
Firebase Hosting deployment through GitHub Actions.

## How it is wired
```mermaid
flowchart TD
H["src/index.html"] --> APP["app.js"]
APP --> G["gauge.js"]
APP --> I["i18n.js"]
PO["translations/languages"] --> J["po-to-json.js"]
J --> I
B["scripts/build.js"] --> FB["firebase.json"]
```

## Trying it
```bash
npm install
npm run build -- staging
python3 -m http.server -d dist
```

## Cost and gotchas
Node 20 minimum.
Issues and PRs are reserved for collaborators; AI-generated PRs without review are closed.

## What it is not
Not the measurement server.
Not a tool open to unsolicited contributions.

## Alternatives
None named in the README.

## For you
Skip it, since it is the front end of one specific site; the data interest is in the measurements, not here.
