# karpathy/char-rnn

> Lua/Torch code to train character-level RNN, LSTM or GRU language models.

## The problem
Understanding how a recurrent network learns to generate text requires a readable, trainable implementation.

## What it actually does
`train.lua` reads mini-batches from an `input.txt` file via `CharSplitLMMinibatchLoader.lua` and trains a multilayer LSTM, GRU or RNN model. `sample.lua` reloads a checkpoint to generate text (temperature, seed text). Checkpoints are written to `cv/`.

## How it is wired
```mermaid
flowchart TD
  A["data/tinyshakespeare/input.txt"] --> B["util/CharSplitLMMinibatchLoader.lua"]
  B --> F["train.lua"]
  C["model/LSTM.lua"] --> F
  D["model/GRU.lua"] --> F
  E["model/RNN.lua"] --> F
  F --> H["sample.lua"]
```

## Trying it
```bash
th train.lua -gpuid -1
th train.lua -data_dir data/some_folder -rnn_size 512 -num_layers 2 -dropout 0.5
th sample.lua cv/some_checkpoint.t7 -gpuid -1
```

## Cost and gotchas
Free. Torch (Lua) and LuaRocks packages must be installed; an NVIDIA GPU speeds things up by up to 15 times but a CPU mode exists. Lua is not in the prerequisites list, hence the GPU alone.

## What it is not
Not a modern tool: Torch/Lua is abandoned, and the author recommends torch-rnn instead. No license declared.

## Alternatives
jcjohnson/torch-rnn: a smaller, faster reimplementation, now recommended by the author.

## For you
Ignore: historical and educational interest, but a dead Lua/Torch stack with no license; a recent language model is built in PyTorch.
