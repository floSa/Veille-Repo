# chen-006/meow-ai-arena

> **Archive of competitions** where AI models write bots that face off in games.

## The problem
Classic benchmarks show little about how models code on an open, competitive task.

## What it actually does
For each episode: rules, identical prompt, raw model code, game-by-game results, replays and scoring scripts. You can reproduce the matches or pit your own bot against theirs. Conditions and incidents are recorded.

## How it is wired
```mermaid
flowchart TD
  ST["start.py"] --> WS["workspace/"]
  WS --> BOTS["bots/"]
  BOTS --> TN["tournament/"]
  TN --> RES["results/"]
  RES --> RP["replays/"]
  CM["community/contests/"] --> LB["LEADERBOARD.md"]
```

## Trying it
```bash
sh start.sh
cd ctf
python challenge.py 你的bot.cpp
python community/check.py community/<...>/
```

## Cost and gotchas
Python 3.10 and g++ to challenge the AIs; some episodes compile on Windows only. MIT license with exceptions (Diplomacy replays, a non-commercial competition).

## What it is not
Not a rigorous benchmark: a single attempt per model, and tools and settings influence the scores. Scores from different episodes cannot be compared.

## Alternatives
None cited in the README.

## For you
Worth watching: useful material for designing code agent evaluations, with strong statistical caveats.
