# xnx3/translate

> A JavaScript script that automatically translates a web page, for site publishers.

## The problem
Internationalizing a site requires language files and changes to every page.

## What it actually does
A few lines of script analyze the DOM and translate the texts, including those added dynamically.
A local cache and exclusion or terminology rules tune the result.
The translation service can be self-hosted, with language models.

## How it is wired
```mermaid
flowchart TD
  demo["demo.html"] --> tj["translate.js"]
  tj --> core["translate.core"]
  core --> adm["translate.service-admin"]
  dep["deploy/service.sh"] --> core
  tst["tests/scenarios/"] --> tj
```

## Trying it
No shell command: add the script to the page then call
```javascript
translate.language.setLocal('chinese_simplified');
translate.service.use('client.edge');
translate.execute();
```

## Cost and gotchas
MIT; by default the texts go to external translation services. An enterprise offering is reserved for certain users.

## What it is not
Not a replacement for reviewed localization.
The translate100 model is described by the author as of average quality.

## Alternatives
No competitor named in the README.

## For you
Keep an eye on it for quickly translating an internal interface; first check where the texts go, or self-host the service.
