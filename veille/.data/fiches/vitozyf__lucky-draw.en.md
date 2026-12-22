# vitozyf/lucky-draw

> **Web prize draw** for company parties, with prizes, names and photos.

## The problem
Running a fair raffle that is visible to the whole room requires a dedicated tool.

## What it actually does
Configures the number of participants and the prizes.
Imports names or photos, draws 1, 5, all or a chosen number.
Lets you cancel a winner and reset; offline Windows version.

## How it is wired
```mermaid
flowchart TD
  M1["src/main.js"] --> M2["App.vue"]
  M1 --> R1["router/index.js"]
  R1 --> V1["Home.vue"]
  V1 --> V2["LotteryConfig.vue"]
  V1 --> H1["algorithm.js"]
  V2 --> S1["store/index.js"]
  S1 --> H2["db.js"]
```

## Trying it
No command documented: online demo and Windows installer.

## Cost and gotchas
Free, MIT. Beyond 100,000 participants initialisation is slow; photos limited to 150 KB. README in Chinese.

## What it is not
Not a certified system: "no rigging" is the author's claim.
No server and no multi-user support.

## Alternatives
No alternative named in the README.

## For you
Skip: event entertainment, with no technical value for data.
