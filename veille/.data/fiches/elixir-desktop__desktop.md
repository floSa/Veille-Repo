---
schema: 1
depot: elixir-desktop/desktop
source_readme_sha: 6c1fdedcef819d4c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# elixir-desktop/desktop

> **Bibliothèque** Elixir pour créer des applications bureau et mobiles avec Phoenix LiveView.

## Le problème
Une application web Phoenix ne se transforme pas seule en application native.

## Ce que ça fait vraiment
Route fenêtres, webview, menus et notifications vers trois backends : wxWidgets sur bureau, pont JSON sur mobile, navigateur en mode sans interface. La sélection est automatique.

## Comment c'est branché
```mermaid
flowchart TD
  DX["lib/desktop.ex"] --> W["window.ex"]
  DX --> M["menu.ex"]
  W --> P["platform.ex"]
  M --> P
  P --> WX["backend/wx.ex"]
  P --> J["backend/json.ex"]
  P --> B["backend/browser.ex"]
```

## Essayer
```bash
mix desktop.check_toolchain
```

## Coût et pièges
Elixir et Erlang/OTP requis aux versions de `.tool-versions` ; sur mobile, il faut écrire l'application hôte.

## Ce que ce n'est pas
Ne remplace pas un framework natif et ne sert qu'aux projets Elixir.

## Alternatives
non documenté

## Pour toi
À ignorer sauf si tu travailles en Elixir, ce qui est rare en data et MLOps.

