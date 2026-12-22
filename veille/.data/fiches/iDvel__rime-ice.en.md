# iDvel/rime-ice

> **Configuration and dictionaries** for Simplified Chinese input with the Rime engine.

## The problem
Rime is highly configurable but bare: without a maintained dictionary or schemas, pinyin input is mediocre.

## What it actually does
Provides full pinyin, double pinyin, 9-key keyboard and English, a million bilingual entries, emoji, dates, calculator, component-based lookup and Lua scripts. Go tools generate and check the dictionaries. Works offline.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> R["Client Rime"]
  R --> S["rime_ice.schema.yaml"]
  R --> D["cn_dicts/base.dict.yaml"]
  R --> L["lua/"]
  G["others/script/main.go"] --> C["check.go"]
  C --> D
```

## Trying it
```bash
git clone https://github.com/rime/plum.git plum
cd ~/plum
bash rime-install iDvel/rime-ice
```

## Cost and gotchas
Free. The README asks you to empty the Rime user directory before a manual copy: back up your settings first. Lua must be loaded on Linux.

## What it is not
Not a standalone input method: Rime must be installed. Of no interest to anyone who does not write Chinese.

## Alternatives
- lotem/rime-octagram-data: language model for the luna pinyin schema.
- amzxyz/RIME-LMDG: grammar model trained on more data.

## For you
Skip unless you type Chinese, since the dictionary is not presented as a training corpus.
