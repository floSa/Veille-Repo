# RayWangQvQ/BiliBiliToolPro

> **Automation of daily Bilibili tasks across multiple accounts, with a web panel or console.**

## The problem
Bilibili's daily activities (experience, manga, VIP benefits) have to be repeated by hand.
Across several accounts, it is tedious.

## What it actually does
Runs scheduled tasks through the platform's APIs: QR code login, video watching, coins, live stream lotteries, VIP benefits.
A web panel manages accounts, configuration, schedule and logs; a console host serves external schedulers.
Optional notifications (Telegram, DingTalk, Teams, etc.).

## How it is wired
```mermaid
flowchart TD
  WEB["Web Program.cs"] --> SCH["SchedulerService.cs"]
  CON["Console Program.cs"] --> APP["Application"]
  SCH --> JOB["Web/Jobs"]
  JOB --> APP
  APP --> DOM["DomainService"]
  DOM --> API["BiliBiliAgent"]
  WEB --> DB["BiliDbContext.cs"]
```

## Trying it
No command documented in the README; it points to the Docker, Podman, Helm or executable guides, then to the `Login` task.

## Cost and gotchas
Bilibili cookies are secrets to protect.
Complying with Bilibili's terms is the user's responsibility; automating potentially exposes the account.

## What it is not
Not an official tool; the project says it is intended for learning and testing.
The GitHub Actions recipe is archived and does not activate as is.

## Alternatives
- JunzhouLiu/BILIBILI-HELPER: a cited reference project, to compare for the same use.

## For you
Skip: without a Bilibili account it is useless, and the technical interest is limited to a .NET scheduling example.
