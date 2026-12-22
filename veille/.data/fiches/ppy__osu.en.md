# ppy/osu

> Free, cross-platform **rhythm game**, the new version known as lazer, for players and modders.

## The problem
The legacy client could not evolve freely; this one is open and welcomes new game modes.

## What it actually does
You pick a beatmap, play it according to a "ruleset" and listen to its music. It also supports beatmap editing, difficulty, score, replays and configurable storage. Custom rulesets are possible.

## How it is wired
```mermaid
flowchart TD
  D["osu.Desktop Program.cs"] --> B["BeatmapManager.cs"]
  D --> M["MusicController.cs"]
  B --> C["CatchBeatmapConverter.cs"]
  C --> P["CatchPlayfield.cs"]
  P --> J["CatchJudgement.cs"]
  J --> S["CatchScoreProcessor.cs"]
  D --> ST["OsuStorage.cs"]
```

## Trying it
```bash
git clone https://github.com/ppy/osu
cd osu
dotnet run --project osu.Desktop
```

## Cost and gotchas
Free. Developing requires the .NET SDK; releases exist for Windows, macOS, Linux, iOS and Android.

## What it is not
Not a generic game engine: the base is the osu framework. The stable client remains separate during the transition.

## Alternatives
Not documented.

## For you
Skip it, since it is a C# game with nothing to offer data or AI.
