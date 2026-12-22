# techjarves/Hermes-USB-Portable

> Launchers that install the Hermes agent into a folder or USB stick, with no global installation.

## The problem
Installing an agent requires Python, Node and files scattered across the host machine.

## What it actually does
`launch.bat` or `launch.sh` downloads Python, Node and the Hermes code into the folder.
Redirects `HERMES_HOME` to `data/` to keep keys, sessions and memory on the drive.
Works with remote providers or an already running Ollama.

## How it is wired
```mermaid
flowchart TD
  BAT["launch.bat"] --> SW["setup-windows.ps1"]
  SH["launch.sh"] --> SU["setup-unix.sh"]
  SW --> DATA["data/"]
  SU --> DATA
  SW --> RW["reset-windows.ps1"]
  SU --> RU["reset-unix.sh"]
```

## Trying it
```bash
chmod +x launch.sh
./launch.sh
ollama pull qwen3.6
```

## Cost and gotchas
About 1.5 GB for Windows, 8 GB or more for three systems. API keys are stored in plain text in `data/.env`: encrypt the USB stick.

## What it is not
It is not the agent itself, which is developed by Nous Research. No license declared, and the first launch requires downloading the environments.

## Alternatives
No alternative named in the README.

## For you
Skip it: a simple unlicensed wrapper, with secrets on removable media; better to install Hermes directly or in a container.
