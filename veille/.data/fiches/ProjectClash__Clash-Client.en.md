# ProjectClash/Clash-Client

> **Native rule-based proxy client** for iPhone, iPad, Mac and Apple TV.

## The problem
Using Clash or mihomo profiles on Apple devices requires a dedicated client.
The original Clash repositories have been taken down.

## What it actually does
Apple applications and extensions that read Clash/mihomo YAML profiles and rule providers.
The core and the adapter are in separate repositories, at pinned revisions.
The official version is distributed on the App Store.

## How it is wired
```mermaid
flowchart TD
  L["Dependencies.lock.json"] --> B["scripts/bootstrap.py"]
  B --> C["scripts/configure.py"]
  C --> APP["apple/ClashClient"]
  APP --> UI["ClashClientUI"]
  UI --> KIT["ClashClientKit"]
  C --> CLI["cli"]
```

## Trying it
```sh
git clone https://github.com/ProjectClash/Clash-Client.git
cd Clash-Client
python3 scripts/bootstrap.py
python3 scripts/configure.py
```

## Cost and gotchas
Compiling requires macOS, Xcode 27, XcodeGen, Go and a developer account to sign on a device.
A recent project; there is no source version tag.

## What it is not
It is not a provider of proxy servers.
It is not affiliated with the original authors of Clash.

## Alternatives
No alternative named in the README.

## For you
Skip: personal networking on Apple devices, with no data use.
