# EL4CTEO/blender-skills

> 28 skills and 45 headless tools for a coding agent to build, animate and export Blender scenes.

## The problem
An agent writing Blender Python on its own often produces broken scenes, with no check of the export or the render.

## What it actually does
Each skill describes how to approach a Blender task (modeling, materials, rigging, simulation, rendering, GLB/FBX/USD export) and which tools to run. A `run_in_blender.py` runner launches Blender in the background on a `.blend` and returns JSON with a success status. The README announces a with-and-without-skills comparison on six tasks.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  AG["Agent de code"] --> SK["skills/ (28 skills)"]
  SK --> RUN["run_in_blender.py"]
  RUN --> BL["Blender 5.2 LTS / 5.3 en arrière-plan"]
  BL --> RES["JSON : pass, saved, erreurs"]
```

## Trying it
```bash
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills
python skills/blender-core/scripts/run_in_blender.py --list
python skills/blender-core/scripts/run_in_blender.py --tool qa_check --require-pass -- --objects Cube
```

## Cost and gotchas
Free, but Blender must be installed, plus Python 3.9+ and Node 18+ for the npm route. The npm version may lag behind the repository. Gaussian splats require Blender 5.3.

## What it is not
Not a 3D model generator: the agent does the work, the skills guide and verify it. The visual comparisons come from the author.

## Alternatives
No alternative named in the README.

## For you
Ignore for a data, AI or MLOps profile: Blender 3D is outside your scope, unless you want to study how to write verified skills.
