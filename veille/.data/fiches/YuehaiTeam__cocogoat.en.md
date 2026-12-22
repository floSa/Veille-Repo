# YuehaiTeam/cocogoat

> **Web toolbox** for Genshin Impact: achievement recognition and management, for players.

## The problem
Listing the achievements you have earned by hand takes a long time.
The game does not let you filter them freely or export them.

## What it actually does
PaddleOCR on onnxruntime runs in the browser to read achievements from screenshots.
They can be filtered by category, task or quest.
An optional small Windows client simulates clicks.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> VIEW["src/views/AchievementScanner/"]
  VIEW --> WK["scanner.worker.ts"]
  WK --> OCR["src/modules/ocr.ts"]
  OCR --> ONNX["ppocr.onnx"]
  MAIN --> ST["src/store/index.ts"]
  ST --> OD["src/store/providers/onedrive/"]
```

## Trying it
```bash
pnpm serve
pnpm build
pnpm build:singlefile
```

## Cost and gotchas
Free. The click client requires administrator rights, and input simulation may break the game's rules. The README is in Chinese.

## What it is not
Not an official tool of the game. Several features are still in development.

## Alternatives
None cited in the README.

## For you
Skip it for work, except as a short example of ONNX OCR run in a browser if you need one.
