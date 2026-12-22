# alphagov/govuk-frontend

> **User interface components from the British design system**, for online public services.

## The problem
Every government service that rebuilds buttons and forms degrades consistency and accessibility.

## What it actually does
Provides Nunjucks, Sass and JavaScript components, installable through npm or by copying precompiled files. Helps reach WCAG 2.2 level AA. Maintained by the Government Digital Service.

## How it is wired
```mermaid
flowchart TD
  P["package.json"] --> GF["packages/govuk-frontend"]
  P --> RV["govuk-frontend-review"]
  RV --> T["shared/tasks"]
  RV --> H["shared/helpers"]
  GF --> S["tests/sass-tests"]
  GF --> B["bundler-integrations"]
```

## Trying it
No command written in the README: it points to the installation guide through npm or precompiled files.

## Cost and gotchas
Free. Keep up with new versions. Accessibility still has to be checked on your service, especially if you modify the components, and the supplied JavaScript is expected.

## What it is not
Not a generic kit: it carries the GOV.UK identity. Neither React nor Vue according to the README.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have a contract with a British public service: a style tied to that administration, of no use for data interfaces.
