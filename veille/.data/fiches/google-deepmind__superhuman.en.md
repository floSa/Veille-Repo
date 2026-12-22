# google-deepmind/superhuman

> **DeepMind evaluation sets and mathematical reasoning outputs, for AI researchers.**

## The problem
Measuring a model's mathematical reasoning requires hard problems and human reference grading.

## What it actually does
IMO Bench provides 400 short-answer problems, 60 proof problems and 1000 human gradings.
Aletheia publishes the prompts and outputs of a mathematical research agent.
The repository also contains Lean proofs, including FutureMath, and links to AlphaGeometry.

## How it is wired
```mermaid
flowchart TD
  AB["answerbench.csv"] --> LB["LEAN-IMO-Bench"]
  PB["proofbench.csv"] --> LB
  GB["gradingbench.csv"] --> AR["aletheia/README.md"]
  AR --> TX["Erdos/Erdos.tex"]
  LK["lakefile.toml"] --> EH["ErdosHajnal/Proof.lean"]
```

## Trying it
No documented command: the CSV and LaTeX files are read directly.

## Cost and gotchas
Free. Evaluating a model on these sets costs inference calls at your expense.

## What it is not
It is neither the code of the Aletheia agent nor a runnable evaluation bench: data, outputs and proofs. The agent relies on Gemini Deep Think.

## Alternatives
- google-deepmind/alphageometry: geometry system from the same team.
- google-deepmind/alphageometry2: its next version.

## For you
Keep an eye on it for evaluating an LLM's reasoning, IMO-GradingBench being useful to calibrate an automatic judge.
