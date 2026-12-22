# bbepis/XUnity.AutoTranslator

> Plugin for automatic or manual translation of Unity game text, for players.

## The problem
Many Unity games exist only in a language the player cannot read.

## What it actually does
Intercepts displayed text and sends it to a translation service, or applies manual files.
Installs on its own via ReiPatcher, or with BepInEx, MelonLoader, IPA, UnityInjector.
Caches results and shuts itself off in case of a burst of requests.
Accepts third-party translators, including local language models via Ollama.

## How it is wired
```mermaid
flowchart TD
  CORE["AutoTranslator.cs"] --> TR["src/Translators"]
  CORE --> RR["XUnity.ResourceRedirector"]
  CORE --> COM["XUnity.Common"]
  HAR["0Harmony.dll"] --> CORE
  BEP["BepInEx"] --> CORE
```

## Trying it
No documented command: extract the released archive into the game folder.

## Cost and gotchas
Keyless services are free but unstable; official APIs (Google, Azure, DeepL) bill beyond a quota.
Game text is sent over the internet, and the author disclaims any responsibility for charges.

## What it is not
Not a quality localization, nor an offline tool by default.
Some text engines are disabled until you enable them in the configuration.

## Alternatives
No competing plugin named in the README.

## For you
Skip: the anti-burst safeguards are instructive, but the subject remains game modding.
