# nyosegawa/speech.cpp

> C++ command and library for local speech synthesis, transcription, voice detection and diarization.

## The problem
Running TTS and ASR locally often requires Python, CUDA and an assembly of disparate models.

## What it actually does
A `speech` command and a `libspeech` library (C API) on ggml, CPU, Metal or Vulkan. Downloads models by name from Hugging Face: Qwen3-TTS, Qwen3-ASR, Parakeet, Silero VAD, diarization, audio enhancement, dialogue. `speech serve` imitates the OpenAI audio API. CER and latency measurements are published.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    C["speech CLI"] --> L["libspeech"]
    L --> G["ggml CPU Metal Vulkan"]
    H["Hugging Face"] --> M["Modèles GGUF"]
    M --> L
    S["speech serve"] --> L
    O["Client OpenAI"] --> S
```

## Trying it
```sh
curl -fsSL https://raw.githubusercontent.com/nyosegawa/speech.cpp/main/install.sh | sh
speech tts qwen3-tts-0.6b --voice ryan -o hello.wav "Hello. It will be sunny in Tokyo tomorrow."
speech asr qwen3-asr-0.6b hello.wav
speech serve --open
```

## Cost and gotchas
Free, but models weigh from 0.3 to 80 GB. Licenses are per model (KLab-ASR: non-commercial). The server listens locally without authentication.

## What it is not
Not a cloud service. The benchmarks mostly cover Japanese, so they do not hold for all languages.

## Alternatives
No alternative named in the README.

## For you
Adopt for local voice: a single binary, OpenAI-compatible API, quantified benchmarks.
