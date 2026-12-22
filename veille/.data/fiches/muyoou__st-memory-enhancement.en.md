# muyoou/st-memory-enhancement

> **SillyTavern extension** that adds long-term memory in editable tables to role play.

## The problem
A model forgets characters, objects and events over a long conversation. Implicit memory in the context cannot be corrected by hand.

## What it actually does
Stores memory in editable tables, with reusable structure templates. Generates prompts and injects them into the conversation. Refreshes the tables by calling a configured model and can display them in the chat. Settings export to JSON.

## How it is wired
```mermaid
flowchart TD
  EN["index.js"] --> ST["manager.js"]
  ST --> SH["sheet.js"]
  SH --> BA["base.js"]
  RF["absoluteRefresh.js"] --> ST
  RF --> PR["profile_prompts.js"]
  RF --> API["standaloneAPI.js"]
  EN --> CR["tablePushToChat.js"]
```

## Trying it
No command: install from SillyTavern, menu `扩展` then `安装拓展`, with the address:
```bash
https://github.com/muyoou/st-memory-enhancement
```

## Cost and gotchas
Works only in SillyTavern's "chat completion" mode. Each refresh consumes calls to the configured model. Documentation in Chinese.

## What it is not
Neither a vector database nor a memory library for agents: it is a module tied to SillyTavern. With no declared license, reusing the code is not permitted by default.

## Alternatives
No alternative named in the README.

## For you
Watch as a design idea: structured memory in editable tables can be transposed to an agent, but unlicensed code cannot be reused.
