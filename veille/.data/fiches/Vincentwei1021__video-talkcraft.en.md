# Vincentwei1021/video-talkcraft

> Agent skill that turns a spoken script and a voice recording into an animated video with Remotion.

## The problem
Dressing up a "talking head" video with word-synchronized animations takes hours of editing.

## What it actually does
The skill aligns a script to the audio (FireRedASR2 or faster-whisper), writes a SHOTBOOK storyboard, then renders the video with Remotion from 108 animation cards. A three-step validation checks image, sound and review. A `workbench/` lets you touch things up afterwards.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Script + voix"] --> B["scripts/timestamps_cpu.py"]
  B --> C["SHOTBOOK"]
  C --> D["template/cards (Remotion)"]
  D --> E["Rendu"]
  E --> F["Triple validation"]
```

## Trying it
```bash
npx skills add Vincentwei1021/video-talkcraft
# ou
git clone https://github.com/Vincentwei1021/video-talkcraft.git
cd video-talkcraft
ln -s "$(pwd)" ~/.claude/skills/video-talkcraft
```

## Cost and gotchas
Node 18+, Python 3.10+, ffmpeg. A 767 MB alignment model to download; a `node_modules` install weighs about 760 MB. The optional Fish Audio requires an API key.

## What it is not
Not a video editor nor a template site. PolyForm Noncommercial license: any commercial use requires the author's permission. README mostly in Chinese.

## Alternatives
No alternative named in the README (it presents itself as a sister of video-shotcraft).

## For you
Worth watching: interesting for automating explainer videos through an agent, but the non-commercial license and the single maintainer limit professional use.
