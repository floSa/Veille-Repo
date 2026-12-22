# Siddhesh2377/ToolNeuron

> Fully on-device **Android AI assistant**: chat, RAG, voice and local server.

## The problem
Using an assistant on mobile usually sends conversations and documents to a cloud.

## What it actually does
Runs GGUF models with throughput metrics, vision through `mmproj`, RAG on PDF and office documents, voice via sherpa-onnx.
Exposes an OpenAI-compatible HTTP server with a token, and loads plugins in a sandbox.

## How it is wired
```mermaid
flowchart TD
  APP["app"] --> PEXC["plugin-exc"]
  PEXC --> PAPI["plugin-api"]
  APP --> NSRV["native-server"]
  APP --> HXS["hxs"]
  HXS --> HENC["hxs_encryptor"]
  APP --> LIBS["libs aar IA"]
```

## Trying it
```bash
./gradlew :app:compileDebugKotlin
./gradlew :app:installDebug
./gradlew :app:assembleRelease
```

## Cost and gotchas
Free; Android with `minSdk 31`, JDK 17 to compile. The models weigh on memory. Ten PIN failures wipe the data.

## What it is not
No tool calling and no cloud: removed from the scope.
The security described is not presented as audited by a third party.

## Alternatives
- None mentioned in the README.

## For you
Keep an eye on it: a good example of embedded inference and RAG with a local API, but carried by a single person.
