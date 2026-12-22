# chaolucky18/xuexitongScript

> **Auto-play script** for course videos on the Chinese platform Xuexitong.

## The problem
The user wants to chain the videos of a course without clicking.

## What it actually does
Starts the video, moves to the next subsection and tries to skip quiz pages.
Pasted into the console or installed with Tampermonkey.
A variant calls the DeepSeek API through a local service to help with exercises.

## How it is wired
```mermaid
flowchart TD
  V3["v3_optimized.js"] --> BUILD["build-userscript.mjs"]
  BUILD --> USER["v3_optimized.user.js"]
  VER["verify-v3.mjs"] --> V3
  CON["xuexitong-console.js"] --> DLOC["deepseek-local.mjs"]
  DLOC --> REQ["deepseek-request.mjs"]
```

## Trying it
```bash
node scripts/build-userscript.mjs
node tests/verify-v3.mjs
```

## Cost and gotchas
Circumvents the expected tracking of a course: risk of sanction by the platform or the institution.
The assisted variant requires a DeepSeek key at your expense. No license.

## What it is not
Not a learning tool.
It depends on the page structure, which can change.

## Alternatives
No alternative named in the README.

## For you
Skip: cheating on courses on one specific platform, no technical value for you.
