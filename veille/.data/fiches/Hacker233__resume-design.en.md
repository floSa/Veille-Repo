# Hacker233/resume-design

> Frontend of a Chinese drag-and-drop résumé builder site.

## The problem
Laying out a polished résumé and exporting it to PDF without a layout tool.

## What it actually does
Two designers: one focused on the résumé, another free-form with blocks.
PDF and JSON export, editable themes, Word and PPT templates.
Vue 3 on the client side; the full site includes accounts and administration.

## How it is wired
```mermaid
flowchart TD
  AP["src/App.vue"] --> VW["src/views"]
  VW --> OP["src/options"]
  VW --> MT["src/material"]
  VW --> HT["src/http"]
  SD["ssr-data"] --> GP["generate-prerender-data.ts"]
  VC["vite.config.ts"] --> DK["Dockerfile"]
```

## Trying it
```bash
git clone https://github.com/huajian-pro/resume-design.git
cd resume-design
pnpm install
pnpm dev
```

## Cost and gotchas
Node 16 or later. Without its own backend, the application connects to the official server; the backend code is obtained through the author's site.

## What it is not
Not a complete self-hostable application: the backend is not in this repository.
Documentation in Chinese.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a résumé generator dependent on a third-party server, of no technical interest to you.
