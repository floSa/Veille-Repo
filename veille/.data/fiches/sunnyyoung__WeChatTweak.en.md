# sunnyyoung/WeChatTweak

> **Command-line tool that modifies the WeChat client on macOS.**

## The problem
The official WeChat client offers neither multiple instances nor retention of recalled messages.

## What it actually does
Applies a patch to the installed client according to its version, based on `config.json`: blocking message recall, blocking automatic updates, multiple instances.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.swift"] --> CMD["Command.swift"]
  CMD --> CONF["Config.swift"]
  CMD --> PATCH["Patcher.swift"]
  CONF --> JSON["config.json"]
  PKG["Package.swift"] --> MAIN
```

## Trying it
```bash
brew install sunnyyoung/tap/wechattweak
wechattweak versions
wechattweak patch
```

## Cost and gotchas
Free. Modifying the binary may breach WeChat's terms and expose the account; only certain versions are supported.

## What it is not
Not an alternative client or an official product. The very short README describes neither the risks nor the mechanism.

## Alternatives
None named in the README.

## For you
No data or AI interest, and a real risk for the account used.
