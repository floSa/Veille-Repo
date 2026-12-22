# fastfetch-cli/fastfetch

> **Command-line tool** displaying system information, for cross-platform terminal users.

## The problem
Seeing a machine's hardware, system and network address at a glance takes several commands.
neofetch, the previous reference, is no longer active according to the README.

## What it actually does
Written mostly in C, it detects CPU, GPU, memory, OS, network and more, with one implementation per system (Linux, macOS, Windows, BSD, Android, Haiku, SunOS).
Configuration is in JSONC, with presets provided and a format per module.
JSON output is available for scripts.

## How it is wired
```mermaid
flowchart TD
  E["src/fastfetch.c"] --> C["jsonconfig.c"]
  C --> P["presets/"]
  E --> M["modules.c"]
  M --> D["src/modules (cpu, gpu, os)"]
  D --> Pl["src/detection par système"]
  M --> T["src/3rdparty (yyjson)"]
```

## Trying it
```bash
fastfetch
fastfetch -c all.jsonc
fastfetch --gen-config
```

## Cost and gotchas
Free. Some distributions ship old, unsupported versions.
The `Command` module runs shell commands: review any configuration file coming from a third party.

## What it is not
Not a monitoring tool: it gives a snapshot, not tracking over time.
Compatibility outside x86-64 and aarch64 is not guaranteed.

## Alternatives
- neofetch: the historical tool, which fastfetch compares itself to, but judged less maintained and less accurate.

## For you
Adopt it: `--format json` lets you quickly inventory GPU and memory on training machines without writing a dedicated script.
