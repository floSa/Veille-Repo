# Unity-Technologies/ml-agents

> Open-source toolkit for training agents with reinforcement learning in Unity environments.

## The problem
Training an RL agent requires a simulator. Wiring a game engine to a Python trainer by hand is tedious.

## What it actually does
C# packages integrate into Unity scenes, and a Python trainer (PPO, SAC, POCA, imitation BC/GAIL) drives Unity instances via gRPC and Protobuf. Hyperparameters come from YAML files. Gym and PettingZoo wrappers exist, as well as a Dockerfile and Colab notebooks.

## How it is wired
```mermaid
flowchart TD
  CLI["Trainer CLI et Controller"] --> ENV["mlagents_envs"]
  CLI --> YAML["YAML Training Presets"]
  CLI --> ALG["PPO SAC POCA BC-GAIL"]
  ENV --> GRPC["gRPC Protobuf Communicator"]
  GRPC --> UNITY["Unity C# Runtime Package"]
  UNITY --> EX["Example Projects"]
```

## Trying it
```bash
# Aucune commande dans le README : il renvoie au guide
# « Install the ML-Agents Toolkit » de la documentation du package.
```

## Cost and gotchas
Free. You need the Unity editor and a compatible Python version (compatibility table in the docs). The trainer and Unity are separate processes, to be coordinated.

## What it is not
Not a generic RL framework: without Unity, it is useless. The license is present but not identified by GitHub, to be checked before any use.

## Alternatives
No alternative named in the README.

## For you
Worth watching: relevant only if you do RL with Unity simulation; otherwise out of scope.
