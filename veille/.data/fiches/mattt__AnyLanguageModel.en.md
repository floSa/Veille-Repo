# mattt/AnyLanguageModel

> A **Swift drop-in replacement** for Apple's Foundation Models, open to local or remote models.

## The problem
Apple's framework only drives its own models: changing provider means rewriting the code.

## What it actually does
You change the import and keep the same API: sessions, tools, typed outputs with `@Generable`, images. Providers range from Apple, Core ML, MLX and llama.cpp to Ollama, OpenAI, Anthropic and Gemini. Heavy engines are enabled through package traits. Token usage is reported.

## How it is wired
```mermaid
flowchart TD
  LS["LanguageModelSession.swift"] --> LM["LanguageModel.swift"]
  LS --> TL["Tool.swift"]
  LM --> AN["AnthropicLanguageModel.swift"]
  LM --> OL["OllamaLanguageModel.swift"]
  LM --> LO["MLX, CoreML, Llama"]
  AN --> TR["Shared/Transport.swift"]
  MC["AnyLanguageModelMacros"] --> GN["Generable.swift"]
```

## Trying it
In `Package.swift`, no command to run:
```bash
.package(url: "https://github.com/huggingface/AnyLanguageModel", from: "0.13.0")
```

## Cost and gotchas
Swift 6.1 or later. Cloud providers require your keys, which must never be embedded in the application. A SwiftPM bug can make resolution fail with traits.

## What it is not
Not an inference engine: it delegates to other libraries. LiteRT-LM was removed in 0.11.0. Xcode 26 bugs affect older targets.

## Alternatives
None cited in the README as a competitor.

## For you
Worth watching if you do on-device AI on Apple, since it lets you compare local models and APIs without rewriting the code.
