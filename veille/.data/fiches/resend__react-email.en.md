# resend/react-email

> **React components** to write HTML emails compatible with common clients.

## The problem
Coding an email means tables, archaic styling and differences between Gmail, Outlook and the others.

## What it actually does
Provides components (Button, Section, Markdown, Tailwind, etc.), HTML rendering and a TipTap-based editor that exports HTML and plain text. The result is sent with any provider: Resend, SendGrid, AWS SES and others.

## How it is wired
```mermaid
flowchart TD
  ED["packages/editor"] --> RE["packages/react-email"]
  RE --> RN["packages/render"]
  RE --> DEM["apps/demo"]
  RE --> DOC["apps/docs"]
  RN --> EX["examples"]
  CE["create-email"] --> PG["playground/emails"]
```

## Trying it
```sh
npm i react-email@latest
npx skills add resend/react-email
```

## Cost and gotchas
Free under MIT. Sending goes through a third-party provider, whose account and bill are yours.

## What it is not
Not a sending service nor a marketing campaign tool. You have to write in React and TypeScript.

## Alternatives
Not documented.

## For you
Worth watching if your pipelines send email reports from a JavaScript stack, otherwise a Python HTML template is enough.
