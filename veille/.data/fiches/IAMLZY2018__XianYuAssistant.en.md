# IAMLZY2018/XianYuAssistant

> **Automates the management of Xianyu shops: delivery, replies and messages.**

## The problem
A seller of virtual goods has to reply and deliver by hand, at any hour.

## What it actually does
Connects Xianyu accounts via QR code and WebSocket, automatically sends codes after payment and replies by keywords. An AI reply with the Qwen model and a per-product vector store is offered. Random delays avoid being detected as a bot.

## How it is wired
```mermaid
flowchart TD
  VUE["vue-code/src"] --> JV["src/main (Spring Boot)"]
  SOL["scripts/patchright_solver.py"] --> JV
  POM["pom.xml"] --> JV
  DK["Dockerfile"] --> POM
  INS["install.sh"] --> DK
```

## Trying it
```bash
docker run -d \
  --name xianyu-assistant \
  -p 12400:12400 \
  -v $(pwd)/data/dbdata:/app/dbdata \
  -v $(pwd)/data/logs:/app/logs \
  --restart unless-stopped \
  iamlzy/xianyuassistant:latest
```

## Cost and gotchas
Alibaba Cloud key for the AI. Cookies and account tokens are stored in a local database. Slider verification and anti-bot protections can block the account. Java 21 without Docker.

## What it is not
Not an official Xianyu tool. The author reserves it for learning and advises against commercial use. The risk of account sanction remains yours.

## Alternatives
- zhinianboke/xianyu-auto-reply: Python version that served as a reference.

## For you
Skip: tied to a Chinese platform and to detection evasion; only the per-product RAG integration would be worth a look.
