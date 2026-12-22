# jaywcjlove/DevHub

> Offline **toolbox** for developers on macOS, in a single application.

## The problem
Formatting JSON or decoding a JWT pushes you toward websites that you end up trusting with sensitive data.

## What it actually does
Brings together encoding, formatting, JWT, regex, hashing, QR codes, images, API requests and dates.
Integrates with Raycast or the terminal through a URL scheme.
The repository does not contain the application's code, only its presentation and legal texts.

## How it is wired
Simplified diagram based on the repository's contents.
```mermaid
flowchart TD
  R["README.md"] --> RZ["README.zh.md"]
  R --> CH["CHANGELOG.md"]
  R --> FB["feedback.md"]
  R --> PP["privacy-policy.md"]
  RN["renovate.json"] --> R
```

## Trying it
```bash
open "devhub://qrCodeEventGenerator"
```

## Cost and gotchas
The README documents neither price nor installation procedure.
macOS only, application to be installed first; code cannot be audited.

## What it is not
Not an open source project despite being on GitHub.
Does not replace an IDE.

## Alternatives
None named in the README.

## For you
Skip: proprietary Mac-only utility whose code cannot be verified.
