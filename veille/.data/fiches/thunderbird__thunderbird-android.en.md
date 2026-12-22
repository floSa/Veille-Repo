# thunderbird/thunderbird-android

> Multi-account Android **email client**, derived from K-9 Mail.

## The problem
Managing several mailboxes on mobile without exploitation of your data.

## What it actually does
Multiple accounts with a unified inbox; IMAP, JMAP and POP3 protocols.
Code shared between Thunderbird and K-9 Mail, with some features enabled depending on the application.

## How it is wired
```mermaid
flowchart TD
  K9["app-k9mail"] --> COM["app-common"]
  TB["app-thunderbird"] --> COM
  COM --> FM["feature/mail"]
  FM --> BK["backend/"]
  BK --> ML["mail/protocols"]
  COM --> LEG["legacy/"]
```

## Trying it
No command documented; available on Google Play, F-Droid and the GitHub releases.

## Cost and gotchas
Free. A fork must replace the OAuth configuration.

## What it is not
Not an email service: you need an existing account.
Android only.

## Alternatives
K-9 Mail: same code, original identity.

## For you
Skip it for tech watch: a mobile application of no data interest.
