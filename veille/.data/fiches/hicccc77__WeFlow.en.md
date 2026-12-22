# hicccc77/WeFlow

> **Local viewer and exporter** of chat histories, with statistics and annual reports.

## The problem
A messaging app's histories stay locked in and hard to analyze or archive.

## What it actually does
It reads the chats, exports them to JSON, HTML, CSV, Excel or PostgreSQL.
It produces private and group statistics and annual reports.
A local HTTP API exposes messages on port 5031.

## How it is wired
```mermaid
flowchart TD
  IX["main/index.ts"] --> EC["engine-client.ts"]
  IX --> IS["integration-service.ts"]
  IS --> IH["integration-http.ts"]
  PR["engine.proto"] --> EC
  IX --> PL["preload/index.ts"]
  PL --> APP["App.tsx"]
```

## Trying it
```bash
git clone https://github.com/hicccc77/WeFlow.git
cd WeFlow
npm install
npm run dev
```

## Cost and gotchas
A native decryption component must be designed yourself.
Reading third parties' data, blocking message recall: legal and terms-of-use risks.

## What it is not
Not functional on its own.
Not a tool for other people's conversations.

## Alternatives
No alternative named in the README.

## For you
Ignore: sensitive data, a missing component and an unclear license make use hazardous.
