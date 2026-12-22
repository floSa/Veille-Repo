# Christ9038/Ydisks-Xianyu-Helper

> **Self-hosted console** managing several Xianyu seller accounts, for small merchants of virtual goods.

## The problem
Tracking messages, orders and deliveries across several accounts by hand is heavy.

## What it actually does
QR login, messaging, product and order synchronization, code inventory and automatic delivery.
Follow-up rules, replies by keyword or through an OpenAI-compatible AI, multiple notifications.
Data encrypted with AES-256-GCM in SQLite, MySQL or PostgreSQL.

## How it is wired
```mermaid
flowchart LR
  UI["React console"] --> API["Go / chi API"]
  API --> DB["Base SQL"]
  API --> MGR["manager.go"]
  MGR --> ENG["engine"]
  ENG --> WS["WebSocket Xianyu"]
  ENG --> AUTO["Automatisation"]
  ENG -.-> CHR["Playwright Chromium"]
```

## Trying it
```bash
git clone https://github.com/Christ9038/Ydisks-Xianyu-Helper.git
cd Ydisks-Xianyu-Helper
cp .env.example .env
docker compose up -d
```

## Cost and gotchas
Free; the AI key is at your expense if you enable replies. Back up `XIANYU_DATA_KEY`.
Project not authorized by Xianyu or Alibaba: risk of account blocking, and the repository may disappear.

## What it is not
Not an official tool, nor guaranteed to last.
Intended, according to the author, for learning and research.

## Alternatives
None named in the README.

## For you
Skip it: closely tied to a Chinese platform and unofficial interfaces, hence risky and outside your scope.
