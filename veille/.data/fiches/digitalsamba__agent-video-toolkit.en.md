# digitalsamba/agent-video-toolkit

> Toolkit that lets a coding agent produce a complete video: script, voice, images, rendering.

## The problem
Making an explainer video means juggling script, voice-over, visuals, editing and publishing. Every step is manual.

## What it actually does
An agent (Claude Code, Codex, OpenCode) drives models, Remotion templates and skills in this folder. Voice, images and music come from open models deployed on your own cloud GPU (Modal, RunPod). Quality checks (`qc.py`) verify the render. Blender 3D documentation is optional.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["/video"] --> B["Script"]
  B --> C["Assets"]
  C --> D["Audio"]
  D --> E["Preview (npm run studio)"]
  E --> F["Render (npm run render)"]
  F --> G["Publish"]
```

## Trying it
```bash
git clone https://github.com/digitalsamba/agent-video-toolkit.git
cd agent-video-toolkit
uv sync
claude
# puis dans Claude Code : /setup puis /video
# rendu sans clé d'API :
cd examples/hello-world && npm install && npm run render
```

## Cost and gotchas
Node.js 22+ required, uv recommended. Models run on your Modal account ($30/month free on the Starter plan) or RunPod, at your expense beyond that. The README claims $0.33 for a 90 s video.

## What it is not
Not editing software nor a hosted service. Designed first for Claude Code; Codex and Kiro go through experimental migration scripts. The author's use cases are sprint reviews.

## Alternatives
No alternative named in the README.

## For you
Watch: useful if you produce demos or project videos with an agent, but the cloud GPU cost and the single maintainer call for a trial before adoption.
