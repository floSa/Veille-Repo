# UnderleveledBuilder/awesome-short-drama-skills

> Chinese list of agent skills for writing, breaking down and filming short dramas with AI.

## The problem
There are over a hundred skills for scripts, storyboards and video prompts, with no way to know which are reliable or which chain together.

## What it actually does
A catalog of 121 skills and 16 platforms, sorted by type, creation stage and video model (Seedance, MiniMax H3, Kling…). Three series of trials compare skills through blind duels, judged by two models (Opus and GPT), with written limits: only one model tested, a single prompt per series, disagreements between judges. A "short-drama-skill-finder" skill helps you choose.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart TD
  A[Liste de skills] --> B[Par type]
  A --> C[Par étape]
  A --> D[Par modèle vidéo]
  A --> E[evals duels aveugles]
  A --> F[skill-finder]
```

## Trying it
```bash
npx skills add UnderleveledBuilder/awesome-short-drama-skills
```

## Cost and gotchas
Free, but the README is in Chinese and third-party skills should be read before installing ("verified" means cataloged, not tested). Some target paid video services. The maintainer also points to his own credit-based script site.

## What it is not
Not a production tool: a list. The rankings are those of two AI judges, on one model and one theme.

## Alternatives
No alternative cited in the README.

## For you
Ignore for actual use: the domain is Chinese short drama; only the blind-duel evaluation method (the evals/ folder) may inspire you for comparing skills.
