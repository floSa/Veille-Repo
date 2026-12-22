# RealKai42/qwerty-learner

> **Web application** combining English vocabulary memorization and typing practice, for developers.

## The problem
You know English words but hesitate when typing them, for lack of muscle memory.

## What it actually does
You type each word and start over after a mistake, with phonetics, pronunciation, dictation mode and statistics.
CET, GRE, TOEFL dictionaries, programmer vocabulary and APIs (JavaScript, Node, Java, Linux, C#).
Also exists as a VSCode extension and as a desktop application via Tauri.

## How it is wired
```mermaid
flowchart TD
  I["src/index.tsx"] --> P["src/pages"]
  P --> C["src/components"]
  P --> S["src/store"]
  P --> H["src/hooks"]
  P --> D["public/dicts"]
  H --> So["public/sounds"]
  T["src-tauri"] --> V["vite.config.ts"]
```

## Trying it
```bash
git clone https://github.com/RealKai42/qwerty-learner.git
cd qwerty-learner
yarn install
yarn start
```

## Cost and gotchas
Free online. Locally: Node, Git and Yarn. Pronunciation uses Youdao's open API.
GPL-3.0: any modified redistribution stays under GPL.

## What it is not
Not a complete English course, nor a documented spaced repetition application.
Interface and documentation mainly in Chinese.

## Alternatives
not documented

## For you
Keep an eye on it: a small playful typing drill in technical English, with no direct link to data.
