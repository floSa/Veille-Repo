# orestbida/cookieconsent

> **Consent banner** in pure JavaScript, for websites subject to the GDPR.

## The problem
A site that sets cookies must collect and remember consent, by category.

## What it actually does
Based on the architecture: an API initialises the configuration, loads translations, displays the consent and preferences modals, stores the choices in a cookie and enables the scripts of accepted services.

## How it is wired
```mermaid
flowchart TD
  api["api.js"] --> conf["config-init.js"]
  api --> lang["language.js"]
  api --> modals["modals/index.js"]
  modals --> consent["consentModal.js"]
  api --> cookies["cookies.js"]
  api --> scripts["scripts.js"]
```

## Trying it
No documented command; demo and documentation online.

## Cost and gotchas
Free, MIT licence. The README refers all details to cookieconsent.orestbida.com.

## What it is not
Not a guarantee of legal compliance: configuration and actual script blocking remain your responsibility. Not a hosted proof-of-consent service, according to the sheet.

## Alternatives
None named in the README.

## For you
Skip unless you publish a site with trackers: this is web front-end, not data.
