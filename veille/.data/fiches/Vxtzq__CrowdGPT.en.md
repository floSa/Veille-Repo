# Vxtzq/CrowdGPT

> Client for collaboratively training a language model on volunteers' computers.

## The problem
Training a language model costs a lot of GPU time, and only a few organizations can do it.

## What it actually does
The client requests a task from the coordinator, pairs with a volunteer with equivalent hardware, downloads Crowd-v1.6 (658 M parameters), trains on the same data slice, then sends its weight delta. The coordinator compares the two deltas and merges them. The client never runs received code.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    C["client.py"] --> K["Coordinateur CrowdGPT-Server"]
    K --> T["Tâche et paire de volontaires"]
    H["Hugging Face"] --> C
    C --> D["Delta de poids"]
    D --> K
    K --> M["Modèle global"]
```

## Trying it
```bash
curl -sSL https://raw.githubusercontent.com/Vxtzq/CrowdGPT/main/install.sh | bash
crowdgpt --login --user NAME
crowdgpt --headless
crowdgpt --web --no-browser
```

## Cost and gotchas
About 8 GB of disk, 1.4 GB of RAM for the engram table; an NVIDIA, AMD, Intel or Apple GPU is recommended, CPU is very slow. Electricity is on you. Depends on a coordinator hosted in another repository.

## What it is not
Not a tool to train your own model: you lend compute. Benchmarks are on general English, not on reasoning.

## Alternatives
No alternative named in the README.

## For you
Worth watching: an interesting distributed-training idea, but a small model, a third-party coordinator and a young project.
