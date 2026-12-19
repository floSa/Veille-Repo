---
schema: 1
depot: karpathy/char-rnn
source_readme_sha: 6540438971f884ae
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# karpathy/char-rnn

> Code Lua/Torch pour entraîner des modèles de langage RNN, LSTM ou GRU au niveau du caractère.

## Le problème
Comprendre comment un réseau récurrent apprend à générer du texte demande une implémentation lisible et entraînable.

## Ce que ça fait vraiment
`train.lua` lit des mini-lots d'un fichier `input.txt` via `CharSplitLMMinibatchLoader.lua` et entraîne un modèle LSTM, GRU ou RNN multicouche. `sample.lua` recharge un checkpoint pour générer du texte (température, amorce). Des checkpoints sont écrits dans `cv/`.

## Comment c'est branché
```mermaid
flowchart TD
  A["data/tinyshakespeare/input.txt"] --> B["util/CharSplitLMMinibatchLoader.lua"]
  B --> F["train.lua"]
  C["model/LSTM.lua"] --> F
  D["model/GRU.lua"] --> F
  E["model/RNN.lua"] --> F
  F --> H["sample.lua"]
```

## Essayer
```bash
th train.lua -gpuid -1
th train.lua -data_dir data/some_folder -rnn_size 512 -num_layers 2 -dropout 0.5
th sample.lua cv/some_checkpoint.t7 -gpuid -1
```

## Coût et pièges
Gratuit. Il faut installer Torch (Lua) et des paquets LuaRocks ; un GPU NVIDIA accélère jusqu'à 15 fois mais le mode CPU existe. Lua n'est pas dans la liste des prérequis, d'où le GPU seul.

## Ce que ce n'est pas
Pas un outil moderne : Torch/Lua est abandonné, et l'auteur recommande torch-rnn à la place. Aucune licence déclarée.

## Alternatives
jcjohnson/torch-rnn : réimplémentation plus petite et plus rapide, désormais recommandée par l'auteur.

## Pour toi
À ignorer : intérêt historique et pédagogique, mais pile Lua/Torch morte et sans licence ; un modèle de langage récent se fait en PyTorch.

