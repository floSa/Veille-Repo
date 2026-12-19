---
schema: 1
depot: Unity-Technologies/ml-agents
source_readme_sha: bd7f0a028fdfab51
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# Unity-Technologies/ml-agents

> Toolkit open source pour entraîner des agents par apprentissage par renforcement dans des environnements Unity.

## Le problème
Entraîner un agent RL demande un simulateur. Relier un moteur de jeu à un trainer Python à la main est fastidieux.

## Ce que ça fait vraiment
Des paquets C# s'intègrent aux scènes Unity, et un trainer Python (PPO, SAC, POCA, imitation BC/GAIL) pilote des instances Unity via gRPC et Protobuf. Les hyperparamètres viennent de fichiers YAML. Des wrappers Gym et PettingZoo existent, ainsi qu'un Dockerfile et des notebooks Colab.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["Trainer CLI et Controller"] --> ENV["mlagents_envs"]
  CLI --> YAML["YAML Training Presets"]
  CLI --> ALG["PPO SAC POCA BC-GAIL"]
  ENV --> GRPC["gRPC Protobuf Communicator"]
  GRPC --> UNITY["Unity C# Runtime Package"]
  UNITY --> EX["Example Projects"]
```

## Essayer
```bash
# Aucune commande dans le README : il renvoie au guide
# « Install the ML-Agents Toolkit » de la documentation du package.
```

## Coût et pièges
Gratuit. Il faut l'éditeur Unity et une version de Python compatible (table de compatibilité dans la doc). Le trainer et Unity forment des processus séparés, à coordonner.

## Ce que ce n'est pas
Pas un framework RL générique : sans Unity, il ne sert à rien. La licence est présente mais non identifiée par GitHub, à vérifier avant tout usage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pertinent seulement si tu fais de l'RL avec simulation Unity ; sinon hors périmètre.

