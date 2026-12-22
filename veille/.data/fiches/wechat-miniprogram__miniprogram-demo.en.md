# wechat-miniprogram/miniprogram-demo

> **The official sample code for WeChat Mini Programs**, for developers on that platform.

## The problem
Documentation alone does not show how to assemble the APIs, components and cloud functions of a mini program.
You need code that runs.

## What it actually does
`app.json` declares the pages split into subpackages: API, components, XR, extensions, chat.
Some demos call cloud functions (`cloudfunctions`).
An agent demo covers a coffee order: search, choice of options, payment, with authorisation cards.

## How it is wired
```mermaid
flowchart TD
  appjs["miniprogram/app.js"] --> appjson["miniprogram/app.json"]
  appjson --> api["packageAPI"]
  appjson --> comp["packageComponent"]
  appjson --> xr["packageXRFrame"]
  api --> login["cloudfunctions/login"]
  gulp["gulpfile.js"] --> appjs
```

## Trying it
```bash
npm run init
npm install
npm run lint
```

## Cost and gotchas
Requires the WeChat developer tools (then "build npm") and client 6.7.2 or higher; the cloud demos need an environment to be configured.

## What it is not
It is neither a framework nor an application template.
Of no interest outside the WeChat ecosystem; the documentation is in Chinese.

## Alternatives
No alternative named in the README.

## For you
Skip, unless you have to publish a service on WeChat: otherwise nothing carries over to data work.
