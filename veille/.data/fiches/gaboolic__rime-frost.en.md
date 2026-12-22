# gaboolic/rime-frost

> Cleaned-up pinyin configuration and dictionaries for the Rime input method engine.

## The problem
Existing dictionaries have skewed frequencies and useless words. The candidates offered when typing Chinese are then poorly ranked.

## What it actually does
It starts from rime-ice, removes junk entries and recomputes frequencies on a corpus of 745 million characters. It offers full pinyin, double pinyin, auxiliary codes and Lua filters. The author points to a reproducible evaluation.

## How it is wired
```mermaid
flowchart TD
  D["default.yaml"] --> S["rime_frost.schema.yaml"]
  S --> RD["rime_frost.dict.yaml"]
  RD --> CN["cn_dicts/base.dict.yaml"]
  S --> L["lua filtres"]
  P["others/program"] --> CN
```

## Trying it
```bash
git clone --depth 1 https://github.com/gaboolic/rime-frost Rime
cd ~/Library/Rime && git pull
```

## Cost and gotchas
Free, but you need a Rime front end. Cloning into the configuration folder can overwrite an existing setting.

## What it is not
It is not a standalone input method engine. It is only for writing Chinese.

## Alternatives
- 雾凇拼音: the original base, with similar settings.

## For you
Skip it unless you type in Chinese or are studying frequency weighting of a lexicon.
