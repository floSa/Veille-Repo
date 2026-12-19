# ZWD11/house-plan-designer

> Agent skill that turns an apartment plan into a 2D and 3D design HTML page.

## The problem
Measuring walls on a plan, placing furniture and utilities, then checking the dimensions by hand takes hours.

## What it actually does
An agent (Claude Code, etc.) follows `SKILL.md`: Python scripts read an image, PDF or DXF and extract walls and dimensions into a spec. `build.py` generates a single HTML file, then verified by automatic checks (walls, dimension chains, furniture placement) and a `qa.mjs` acceptance test with a real browser. Outputs: 2D/3D, quote, DXF export.

## How it is wired
```mermaid
flowchart TD
  A["SKILL.md"] --> B["scripts/analyze.py"]
  A --> C["scripts/cadvec.py"]
  B --> D["reference/spec-format.md"]
  C --> D
  D --> E["scripts/build.py"]
  E --> F["scripts/wallaudit.py"]
  E --> G["scripts/check.mjs"]
```

## Trying it
```bash
git clone https://github.com/ZWD11/house-plan-designer ~/.claude/skills/house-plan-designer
pip install numpy pillow opencv-python pymupdf ezdxf pypdf
cd scripts && npm install
```

## Cost and gotchas
You need a skills-compatible agent: its calls are at your expense. Python, Node and a local Chrome/Chromium for the checks. The full acceptance run takes about 20 minutes and needs a real graphics card.

## What it is not
Not a turnkey app: it is an agent-driven workflow. Plans without dimensions give a mediocre draft, and load-bearing walls must still be confirmed with an engineering firm. README in Chinese.

## Alternatives
No alternative named in the README.

## For you
Worth watching: outside your field, but the "skill + scripts + automatic checks before delivery" pattern is a good model for making an agent reliable.
