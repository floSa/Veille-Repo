# nisrulz/app-privacy-policy-generator

> **Web wizard** generating privacy policies and terms of use, for app developers.

## The problem
Writing a privacy policy before publishing is tedious for a small publisher.

## What it actually does
A form collects the data processed and produces a text (Simple, No Tracking or GDPR), with mentions of AI, age and location. HTML or Markdown export, works offline as a PWA.

## How it is wired
```mermaid
flowchart TD
  T["src/tpl/page.html"] --> P["public/index.html"]
  L["src/locales/en.json"] --> P
  Y["thirdpartyservices.yml"] --> J["src/js/main.js"]
  G["privacy-gdpr.html"] --> J
  J --> P
  P --> W["tests/wizard-flow.spec.ts"]
```

## Trying it
```bash
make format
make check
make serve
```

## Cost and gotchas
Free. Building locally requires Go 1.27 or later.

## What it is not
Not legal advice: the text follows a template and must be reviewed. Actual compliance depends on your processing.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a quick draft for publishing a prototype, to be validated before any serious use.
