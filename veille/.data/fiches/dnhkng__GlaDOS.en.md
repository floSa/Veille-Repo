# dnhkng/GlaDOS

> **Local voice assistant** with GLaDOS's voice, with memory, vision and MCP tools, for AI tinkerers.

## The problem
Assembling voice, model, memory, vision and tools into a responsive assistant that also knows when to stay quiet is a big job.

## What it actually does
Voice detection, direct audio to Gemma 4 E4B or Parakeet transcription, speech synthesis, web console. Autonomous cores (emotion, memory, vision, search) publish observations that an autonomy core judges before speaking. Routing by token probabilities and MCP tools, including Home Assistant.

## How it is wired
```mermaid
flowchart TD
  vad["audio_io/vad.py"] --> engine["core/engine.py"]
  engine --> llm["core/llm_processor.py"]
  llm --> route["core/routing.py"]
  llm --> tools["core/tool_executor.py"]
  tools --> mcp["mcp/manager.py"]
  bus["autonomy/event_bus.py"] --> llm
  engine --> tts["TTS/tts_glados.py"]
```

## Trying it
```bash
git clone https://github.com/dnhkng/GLaDOS.git
cd GLaDOS
python scripts/install.py
bash scripts/run_llamacpp.sh
uv run --no-sync glados webapp --config configs/glados_webapp_config.yaml
```

## Cost and gotchas
Python 3.12+, a CUDA `llama-server` to install separately and two GGUF files to download by hand. Search goes through Exa, an external service; `allowed_hosts` is not authentication.

## What it is not
Not a turnkey product: macOS is experimental, AMD performance remains to be validated and no fixed latency is promised.

## Alternatives
None named in the README.

## For you
Watch it: single-token routing and the shared inference scheduler are good ideas to reuse for a local agent.
