# Leonxlnx/cinetic

> Motion design skill for coding agents: storyboard, animation, music-synced editing and export control.

## The problem
A coding agent producing a launch or explainer video has no art direction and no tools for pacing and export control.

## What it actually does
Cinetic Studio (Python) gives the agent direction guides, eight composition effects, tools for lettering, sound and pacing, and export control. A Remotion kit (React) lets films be coded and edited. The brief goes through `SKILL.md`; the agent delivers the film and its source code.

## How it is wired
```mermaid
flowchart TD
  mk[".claude-plugin/marketplace.json"] --> ssk["SKILL.md"]
  ssk --> scr["scripts/fx.py, motion.py, tempo.py"]
  ssk --> sref["references/directing.md et effects.md"]
  nw["scripts/new-film.mjs"] --> films["src/films/forge/Film.tsx"]
  films --> kt["src/kit/index.ts"]
  kt --> lib["src/kit/library/type/ et ui/"]
  evs["evals/studio.py"] --> ssk
```

## Trying it
```bash
npx skills add Leonxlnx/cinetic --skill cinetic-studio
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```

## Cost and gotchas
Free. Python 3.10+ and FFmpeg (libx264, ffprobe) required; the Remotion kit also assumes Node, not specified in the README provided. Default films are 1920×1080 at 60 frames per second.

## What it is not
Not a video editor: the agent writes the film's code. The quality of the films shown is the author's own, not verified here.

## Alternatives
No alternative named in the README.

## For you
Ignore for a data, AI or MLOps profile: motion design is outside your scope, except for demo videos.
