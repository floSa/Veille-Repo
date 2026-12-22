# Vendicated/Vencord

> Discord **client modification** with plugins and themes, against its terms of service.

## The problem
The official Discord client cannot be customised.

## What it actually does
Injects code into the client or the browser, with over a hundred built-in plugins and a CSS editor.
Blocks Discord's analytics and crash reports.
Optional settings sync.

## How it is wired
```mermaid
flowchart TD
  ENT["Vencord.ts"] --> PL["src/plugins"]
  PL --> API["src/api"]
  PL --> UT["src/utils"]
  MN["src/main"] --> NAT["VencordNative.ts"]
  BR["browser"] --> ENT
```

## Trying it
No command documented; download from vencord.dev.

## Cost and gotchas
Discord account required. Client modifications violate the terms of service: risk of account deactivation.

## What it is not
Not a product affiliated with Discord.
Not risk-free for an important account.

## Alternatives
None named as an alternative in the README.

## For you
Skip: messaging customisation with a risk to the account, unrelated to your job.
