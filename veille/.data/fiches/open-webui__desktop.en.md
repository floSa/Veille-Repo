# open-webui/desktop

> Open WebUI desktop app, to chat with local or remote models without Docker.

## The problem
Installing Open WebUI usually requires a terminal or a container.
Switching between several servers is tedious.

## What it actually does
It runs Open WebUI on the machine or connects to an existing server, with several simultaneous connections.
An optional llama.cpp engine downloads and runs models offline.
A shortcut opens a floating chat bar with screenshot capture, and another voice dictation.
Updates arrive in the background.

## How it is wired
```mermaid
flowchart TD
  app["App.svelte"] --> main["Main.svelte"]
  main --> conn["Connections.svelte"]
  proc["index.ts Electron"] --> llama["llamacpp.ts"]
  llama --> hf["huggingface.ts"]
  proc --> host["Open WebUI local"]
  conn --> remote["Serveur Open WebUI distant"]
```

## Trying it
No command documented: download your platform's installer from the releases.

## Cost and gotchas
Internet required on first launch; 16 GB of RAM and 5 GB of disk for local models, 4 GB in remote mode.

## What it is not
Not a stabilised product: the README announces an early alpha where things may break.
Not a model engine in itself apart from the llama.cpp option.

## Alternatives
None named in the README.

## For you
Watch: handy for testing local LLMs or plugging into a team server, but the alpha state rules out depending on it.
