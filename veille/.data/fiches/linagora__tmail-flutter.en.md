# linagora/tmail-flutter

> **JMAP mail client** for mobile, tablet and web, for users and hosting providers.

## The problem
IMAP is verbose, poorly synchronised and costly on mobile.
A client suited to JMAP is needed.

## What it actually does
Flutter application for Android, iOS and web, usable with any JMAP server.
It adds features specific to the Twake Mail back end.
A web Docker image and a compose file with a demo server are provided.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> F["lib/features"]
  F --> CORE["core/lib"]
  F --> MOD["model/lib"]
  F --> FCM["fcm et scribe"]
  M --> IOS["ios"]
  M --> AND["android/app"]
  T["integration_test"] --> F
```

## Trying it
```bash
docker build -t tmail-web:latest .
docker run -d -ti -p 8080:80 --name web tmail-web:latest
docker compose up -d
```

## Cost and gotchas
A JMAP server is required; the test compose setup requires generating JWT keys and contains demo accounts.
AGPL-3.0; 367 open issues.

## What it is not
It is not a mail server.
It is not an IMAP client.

## Alternatives
No alternative named in the README.

## For you
Skip it: email, unrelated to data, unless you explicitly need a JMAP client.
