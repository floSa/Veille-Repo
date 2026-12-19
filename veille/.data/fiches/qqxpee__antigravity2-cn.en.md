# qqxpee/antigravity2-cn

> Simplified and traditional Chinese translation pack for the Antigravity client, installed by injection into the application.

## The problem
The Antigravity client exists only in English, which hinders Chinese-speaking users.

## What it actually does
An install script calls `localization_engine.js`, which opens `app.asar`, injects patches for the main process and the preload, then loads JSON dictionaries at display time. Switches between simplified Chinese, traditional Chinese and English without a restart. Manual update by default, with backup and rollback.

## How it is wired
```mermaid
flowchart TD
  I["install_win.bat / install_mac.command / install_linux.sh"] --> E["localization_engine.js"]
  E --> A["src/asar_patcher.js"]
  A --> M["src/main_patches.js"]
  A --> P["src/preload_runtime.js"]
  D["dicts/ et dicts_tw/"] --> P
  R["scripts/ensure_localized.js"] --> E
```

## Trying it
```bash
git clone https://github.com/qqxpee/antigravity2-cn.git
./install_linux.sh
node localization_engine.js --huifu   # désinstaller et restaurer l'anglais
```

## Cost and gotchas
Free, but it modifies the `app.asar` file of a third-party application (an `app.asar.bak` backup is created). Node.js required. An official update can undo the translation. Windows option: copying a third-party proxy `.dll` into the installation.

## What it is not
Not an official translation nor a tool of the Antigravity client itself. Documentation almost entirely in Chinese.

## Alternatives
Original dictionary cited: yiheng8023/antigravity-chinese. Windows proxy cited: yuaotian/antigravity-proxy.

## For you
Ignore: useful only if you use Antigravity in Chinese, and it touches the binaries of a third-party application.
