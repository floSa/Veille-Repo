# geekan/HowToLiveLonger

> **Longevity guide** summarizing studies on diet, exercise and sleep.

## The problem
Health advice circulates without a verifiable source.

## What it actually does
64 study summaries with practical advice and links to the publications, in several languages.
The JSON data is assembled into an `index.html` page readable offline.
A skill lets an agent answer while citing the studies.

## How it is wired
```mermaid
flowchart TD
  E["data/evidence.json"] --> B["scripts/build.py"]
  L["locales"] --> B
  T["index.template.html"] --> B
  B --> I["index.html"]
  V["validate.py"] --> E
  E --> S["SKILL.md"]
```

## Trying it
```bash
npx skills add geekan/HowToLiveLonger --skill howtolivelonger
```

## Cost and gotchas
Free, under Unlicense. Offline reading only requires downloading the repository.

## What it is not
Not medical advice. Summaries do not replace reading the studies or evaluating them critically.

## Alternatives
None named in the README.

## For you
Skip it for work, but the sourced JSON plus skill setup is a simple example to imitate.
