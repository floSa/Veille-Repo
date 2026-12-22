# weidong-repo/AIResume

> **A web resume editor in Chinese with templates and AI writing assistance.**

## The problem
Formatting a resume and rephrasing your experience takes time.
Practising defending it in an interview is hard on your own.

## What it actually does
Editing with live preview, interchangeable templates and PDF export.
The AI rephrases, digs deeper into an experience and simulates an interview.
Data persists in the browser; the API must be OpenAI-compatible, through a Cloudflare proxy.

## How it is wired
```mermaid
flowchart TD
  EDIT["resumeEdit.vue"] --> STORE["useResumeStore.ts"]
  PREV["resumePreview.vue"] --> TPL["src/template"]
  EDIT --> API["src/api/qwenAPI.ts"]
  DEEP["aiDeep/index.vue"] --> API
  API --> WK["aiWorker.ts"]
  WK --> PX["worker.js"]
```

## Trying it
```bash
git clone https://github.com/weidong-repo/AIResume.git
cd AIResume
npm install
npm run dev
```

## Cost and gotchas
Node 18 or newer. The key and the proxy are on you, and the resume content goes to the model provider.

## What it is not
Not a drag-and-drop visual designer: that is still planned.
With no declared license, reuse is not permitted by default.

## Alternatives
None cited in the README.

## For you
Skip: interface in Chinese, no license and little activity.
