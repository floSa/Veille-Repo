---
schema: 1
depot: webui-dev/webui
source_readme_sha: 61e88d7c9cc18161
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# webui-dev/webui

> **Bibliothèque C** qui utilise un navigateur installé comme interface graphique d'un programme.

## Le problème
Les toolkits graphiques classiques sont lourds, et Electron embarque un navigateur entier.

## Ce que ça fait vraiment
Sert les pages avec CivetWeb et dialogue en WebSocket avec le navigateur, dans un profil privé.
Le pont TypeScript est converti en C par `js2c.js` et embarqué dans `webui.c`.
WebView est optionnel ; des enveloppes existent pour Python, Go, Rust, Zig et d'autres.

## Comment c'est branché
```mermaid
flowchart TD
  B1["bridge/webui.ts"] --> B2["js2c.js"]
  B2 --> B3["webui_bridge.h"]
  B3 --> L2["src/webui.c"]
  L1["include/webui.h"] --> L2
  L2 --> L3["civetweb.c"]
  L2 --> L4["win32_wv2.cpp"]
```

## Essayer
```sh
make
make WEBUI_USE_TLS=1
```

## Coût et pièges
Gratuit ; il faut un compilateur C, et OpenSSL pour le TLS. La version affichée est une bêta (2.5.0-beta.4).
L'utilisateur final doit avoir un navigateur.

## Ce que ce n'est pas
Pas un framework d'interface : HTML et CSS restent à écrire.
Plusieurs enveloppes de langages sont incomplètes.

## Alternatives
Aucun dépôt nommé ; le README compare avec Tauri, Qt, Electron et NW.js.

## Pour toi
À suivre pour habiller un outil Python ou C++ d'une interface légère, en vérifiant d'abord la maturité de l'enveloppe Python.

