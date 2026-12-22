# zyronon/douyin

> **A mobile imitation of TikTok** in Vue 3, for learning front-end development.

## The problem
Achieving the smoothness of a native short-video app on the web is a hard exercise to learn without a complete example.

## What it actually does
A Vue 3, Vite and Pinia app with a video feed, profile, messages and shop.
There is no real server: `axios-mock-adapter` intercepts the calls and returns local JSON.
The videos come from Douyin creators, the images from Xiaohongshu notes.
A series of articles explains the components.

## How it is wired
```mermaid
flowchart TD
  main["main.ts"] --> app["App.vue"]
  main --> router["router/index.ts"]
  router --> home["pages/home/index.vue"]
  home --> player["BaseVideo.vue"]
  app --> store["store/pinia.ts"]
  store --> user["api/user.ts"]
  user --> req["utils/request.ts"]
```

## Trying it
```bash
docker run -d -p 80:80 ghcr.io/zyronon/douyin-vue:latest
git clone https://github.com/zyronon/douyin.git
cd douyin
npm install
npm run dev
```

## Cost and gotchas
Free. You have to clone with git (the zip does not work) and switch the browser to mobile mode.
The README forbids commercial use; the video content belongs to third parties.

## What it is not
Not a usable social network: no real API, no storage, no recommendation.
The author describes it as a project in early development.

## Alternatives
None cited in the README.

## For you
Skip: a mobile front-end exercise with no recommendation engine and no data usable for a data or AI profile.
