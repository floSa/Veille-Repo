# SinaXhpm/Submarine

> Cross-platform **SSH and SFTP client** bringing together terminal, files, tunnels and Docker per server.

## The problem
Juggling PuTTY, WinSCP and a tunnel manager fragments work on remote servers.

## What it actually does
Per-server tabs: terminal, SFTP browser, port forwarding, folder mirroring, Docker management, system info.
Encrypted profiles (Argon2id, AES-256-GCM) with optional sync.

## How it is wired
```mermaid
flowchart TD
  APPT["App.tsx"] --> COMP["components"]
  COMP --> UTIL["util"]
  UTIL --> SSH["ssh_manager.rs"]
  SSH --> SFTP["shell_sftp.rs"]
  SSH --> TUN["tunnel.rs et mirror.rs"]
  VAULT["vault_backup.rs"] --> SSH
```

## Trying it
```bash
git clone https://github.com/sinaxhpm/submarine
cd submarine
npm install
npm run tauri dev
```

## Cost and gotchas
Free; unsigned binaries. Node 20+ and Rust 1.90+ to compile. Sync goes through the author's server.

## What it is not
Not an audited tool: the README describes the encryption without external review. Code written with Claude according to the author.
No folder mirroring on Android.

## Alternatives
- No competing repo named with a link; the README compares itself to PuTTY, WinSCP and MobaXterm.

## For you
Keep an eye on it: handy for driving remote GPU machines and their containers, but you entrust keys to a young project.
