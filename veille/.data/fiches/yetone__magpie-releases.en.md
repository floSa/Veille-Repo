# yetone/magpie-releases

> **Distribution repository** for magpie binaries, whose README does not describe what it does.

## The problem
Not documented for magpie itself; the repository is used to publish its releases.

## What it actually does
A `v*` tag builds, signs and publishes the macOS, Windows and Linux binaries.
Scripts update the Homebrew, Scoop and Nix formulas and the winget manifests.

## How it is wired
```mermaid
flowchart TD
  a["latest.sh"] --> d["update-tap.sh"]
  d --> e["Formula/magpie.rb"]
  d --> g["bucket/magpie.json"]
  d --> j["nix/sources.json"]
  j --> i["flake.nix"]
  d --> k["winget"]
```

## Trying it
```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
brew install magpie
```

## Cost and gotchas
Pricing model not documented. Linux requires GTK 3 and WebKitGTK 4.1; review the `curl | sh` install script before running it.

## What it is not
Not the magpie source code.
No declared license.

## Alternatives
- None cited in the README.

## For you
Skip: nothing here lets you judge what the application does; check the website before installing.
