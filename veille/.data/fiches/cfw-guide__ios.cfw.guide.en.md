# cfw-guide/ios.cfw.guide

> **Web guide to modifying iOS, from stock state to jailbreak.**

## The problem
Jailbreak methods vary by device and version, and scattered tutorials go stale quickly.

## What it actually does
VuePress site of Markdown pages per language.
Device lists in JSON feed dynamically generated pages.
Translations go through Crowdin.

## How it is wired
```mermaid
flowchart TD
  EN["docs/en_US"] --> CFG["config.js"]
  DEV["deviceList.js"] --> PLG["plugins/dynamicPages"]
  JBJ["jailbreak.js"] --> PLG
  CFG --> TH["emiyl-theme"]
  CW["crowdin.yaml"] --> IT["docs/it_IT"]
```

## Trying it
```bash
git clone https://github.com/cfw-guide/ios.cfw.guide.git --recursive
cd ios.cfw.guide
yarn install
yarn dev
```

## Cost and gotchas
Free, Node 12 and Yarn 1 to run the site. Following the guide puts the risks on your device.

## What it is not
It is not a jailbreak tool but documentation. Translations are not submitted by pull request.

## Alternatives
No alternative named in the README.

## For you
Skip, since modifying an iPhone has nothing to do with your job.
