# GlassHaven/Haven

> **Android workspace** bringing together SSH, remote desktops, files, local Linux and AI agents.

## The problem
Administering servers from a phone means juggling several applications.

## What it actually does
SSH and Mosh terminal, VNC, RDP and SPICE desktops, SFTP, SMB and cloud files, email and FFmpeg transcoding.
A local Linux through PRoot or a UML kernel, without root.
An optional MCP server exposes about 230 tools to an agent, with consent and auditing; a chat accepts self-hosted or API models.

## How it is wired
```mermaid
flowchart TD
  app["app/src"] --> term["feature/terminal"]
  app --> conn["feature/connections"]
  app --> sftp["feature/sftp"]
  term --> ssh["core/ssh"]
  conn --> tunnel["core/tunnel"]
  conn --> rdp["rdp-kotlin/rust"]
  sftp --> rclone["rclone-android"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/GlassHaven/Haven.git
cd Haven
./gradlew assembleDebug
```
The Rust, cargo-ndk, Go and gomobile toolchains are required.

## Cost and gotchas
Free; API models are at your expense. GitHub and F-Droid sign with different keys: switching channel erases the data.
The code is mostly written by a local model, according to the README.

## What it is not
It is not a lightweight tool: the scope is very broad.
Giving an agent control of remote access calls for caution, even with consent.

## Alternatives
No alternative named in the README.

## For you
Worth following for its on-device MCP server, but assess security before putting production keys in it.
