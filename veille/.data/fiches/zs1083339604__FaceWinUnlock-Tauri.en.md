# zs1083339604/FaceWinUnlock-Tauri

> **Windows unlock** by face recognition with an ordinary webcam, for personal PCs.

## The problem
Without a Windows Hello-compatible infrared camera, you retype your password at every lock.

## What it actually does
A Vue and Tauri interface registers faces and accounts. A Credential Provider DLL, injected into the sign-in screen, talks over a named pipe. OpenCV recognition triggers sending the credentials, stored encrypted in local SQLite, with liveness detection.

## How it is wired
```mermaid
flowchart TD
  A["App.vue"] --> B["stores/faces.js"]
  B --> C["utils/sqlite.js"]
  B --> D["lib.rs"]
  D --> E["faces.rs"]
  D --> F["proc.rs"]
  F --> G["CPipeListener.rs"]
  G --> H["CSampleProvider.rs"]
```

## Trying it
No command documented: download through Chinese sharing links, then initialization in the application.

## Cost and gotchas
Modifies the registry and Winlogon: a failure can block access to the desktop, and repeated wrong passwords lock the account. PIN codes are not supported.

## What it is not
Not a secure equivalent of Windows Hello: 2D recognition is fooled by a photo or a video. No longer open source since March 2026: the published code stops at version 0.3.2, without the Rust core.

## Alternatives
None cited in the README.

## For you
Skip it: entrusting your Windows password to a closed, bypassable binary is a disproportionate risk.
