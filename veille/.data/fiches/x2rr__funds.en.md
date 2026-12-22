# x2rr/funds

> A Chrome and Edge extension tracking the real-time estimate of Chinese funds.

## The problem
Following your funds during market hours means opening websites.
Computing gains and losses by hand takes time.

## What it actually does
It shows changes and gains in a badge and a small window.
You enter fund codes, units and cost to compute the estimated return.
It shows charts, stock holdings, managers and market indices.
The list syncs through an account and can be exported.

## How it is wired
```mermaid
flowchart TD
  man["manifest.json"] --> bg["background.js"]
  man --> pop["popup/App.vue"]
  man --> opt["options/App.vue"]
  pop --> det["fundDetail.vue"]
  det --> ch["charts.vue"]
  bg --> hol["holiday.json"]
```

## Trying it
```bash
npm i
npm run watch:dev
npm run build
npm run build-zip
```

## Cost and gotchas
Free; the recommended installation is through the Chrome Web Store, the manual CRX does not auto-update.
Sync goes through a hosted account service.

## What it is not
Not a trading tool or financial advice.
Chinese interface, centred on the Chinese market; the Firefox version has been removed.

## Alternatives
No alternative repository named in the README.

## For you
Skip: personal tracking of Chinese funds, of no interest for data or AI work.
