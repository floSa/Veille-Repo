# AIGODLIKE/AIGODLIKE-ComfyUI-Translation

> A **ComfyUI plugin** translating the interface and nodes, for non-English-speaking users.

## The problem
ComfyUI's interface and nodes were only in English.

## What it actually does
Translates menus, search, right-click and nodes from per-language JSON files, with one-click switching.
Covers many third-party nodes, mostly in Simplified Chinese.
The author announces it is stopping: ComfyUI now offers built-in translation.

## How it is wired
```mermaid
flowchart TD
  PY["__init__.py"] --> MAIN["main.js"]
  MAIN --> LM["LocaleMap.js"]
  MAIN --> MT["MenuTranslate.js"]
  LM --> ZH["zh-CN"]
  LM --> JA["ja-JP"]
  EX["example/Menu.json"] -.-> ZH
```

## Trying it
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION.git
```
Then restart ComfyUI.

## Cost and gotchas
Free, no declared licence. Changing language loses custom names.
Some Enum-type options remain untranslated.

## What it is not
Not maintained: do not install it on a new machine.
French does not appear in the dictionaries listed by the diagram.

## Alternatives
- Comfy-Org/ComfyUI: use its native translation, which the project points to.

## For you
Skip it: abandoned by its author, ComfyUI's built-in localisation does the job.
