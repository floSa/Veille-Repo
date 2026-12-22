---
schema: 1
depot: steveseguin/social_stream
source_readme_sha: 4b20e17d208ab1d2
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# steveseguin/social_stream

> **Agrégateur de chats** en direct avec overlays OBS, pour les streamers multiplateformes.

## Le problème
Diffuser sur plusieurs plateformes disperse les messages entre autant de fenêtres.
Les afficher à l'écran demande un outil par service.

## Ce que ça fait vraiment
Des scripts capturent le chat de YouTube, Twitch, TikTok, Kick et autres, et le réunissent dans un tableau unique.
On filtre, met en avant des messages, affiche des alertes et lit le chat en synthèse vocale.
Il automatise des actions et se connecte à des services d'IA ou à Ollama.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["sources/"] --> BG["background.js"]
  WS["sources/websocket"] --> BG
  BG --> CORE["overlays/core.js"]
  TH["themes"] --> OV["overlays/templates"]
  CORE --> OV
  BG --> AI["ai.js"]
  AI --> TTS["thirdparty/piper"]
```

## Essayer
```bash
bash scripts/validate-configs.sh
git config core.hooksPath .githooks
```
Commandes de développement ; l'usage passe par l'application de bureau ou l'extension à télécharger.

## Coût et pièges
Gratuit, mais certaines IA et voix externes exigent un compte ou une API payante. Traiter l'identifiant de session comme un secret. Désinstaller une extension non empaquetée efface ses réglages.

## Ce que ce n'est pas
Pas un logiciel de diffusion : il complète OBS ou Streamlabs.
La capture dépend des pages de chaque plateforme et son étendue varie. L'application de bureau est dans un autre dépôt, `steveseguin/ssn_app`.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu diffuses en direct, car son intégration d'IA reste accessoire au streaming.

