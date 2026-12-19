# nickrunning/wechat-selkies

> WeChat and QQ Linux client in Docker, usable from a browser thanks to Selkies WebRTC.

## The problem
Using WeChat or QQ on a server or remotely forces you to install the client locally.

## What it actually does
Packages the official Linux client in a Docker image, displayed in the browser by Selkies (AMD64 and ARM64). Handles persistence, file transfer, Chinese input and optional GPU. An API (`/api/pelorus/`) and a skill let an agent open a conversation, read the visible messages or send some.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  B["Navigateur"] -->|"HTTPS :3001"| SEL["Selkies WebRTC"]
  SEL --> WX["Client WeChat / QQ Linux"]
  API["API Pelorus"] --> WX
  AG["Agent + skill"] --> API
  CFG[("./config")] --- WX
```

## Trying it
```bash
docker run -it --env-file .env -p 3001:3001 -v ./config:/config ghcr.io/nickrunning/wechat-selkies:latest
docker compose up -d
npx skills add nickrunning/wechat-selkies --skill wechat-selkies
```

## Cost and gotchas
Free. A `.env` with a non-empty `PASSWORD` is required. Back up `/config` before an update. WeChat may ask for a QR code scan again. The project is not affiliated with Tencent and declares non-commercial use.

## What it is not
Not an alternative client: it is the official application behind a browser. Giving an agent access to your messaging via the API is a risk to assess. The README is in Chinese.

## Alternatives
xiaoheiCat/docker-wechat-sogou-pinyin: cited in the links, another WeChat Docker image.

## For you
Ignore for a data, AI or MLOps profile: a messaging utility unrelated to your work.
