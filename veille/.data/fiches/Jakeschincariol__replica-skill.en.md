# Jakeschincariol/replica-skill

> Eleven Claude skills to rebuild the features of an existing application, then rename it and launch it.

## The problem
Reproducing the functional scope of an application takes chained steps: analysis, architecture, design, code, tests, branding, release.

## What it actually does
Each skill reads what the previous one wrote in a `replica/` folder: reconnaissance, architecture, design, build, backend, tests, parity diff, user reviews, branding, launch, deployment. Six dependency-free Python tools: image diff, parity score, contrast, review analysis, brand sweep, store listing check. The tools' tests run with unittest.

## How it is wired
```mermaid
flowchart LR
  REC["replica-recon"] --> ARC["replica-architect"]
  ARC --> DES["replica-design"]
  DES --> BLD["replica-build"]
  BLD --> TST["replica-test"]
  TST --> DIF["replica-diff"]
  DIF --> DEP["replica-deploy"]
```

## Trying it
```bash
/plugin marketplace add Jakeschincariol/replica-skill
/plugin install replica-skill@replica-skill
python3 -m unittest discover -s tests -v
```

## Cost and gotchas
Free, no key. Python 3.8 or later for the tools. Real elapsed time is high for complex apps; the README says a spreadsheet cannot be cloned. The whole thing remains a chain of prompts, to be checked at every step.

## What it is not
Not a code copier: the README promises clean-room, no code, no logo, no content. No legal advice: have trademark and terms checked before selling.

## Alternatives
No alternative named in the README.

## For you
Ignore: aimed at commercial cloning of consumer apps, with no direct link to data, AI or MLOps work.
