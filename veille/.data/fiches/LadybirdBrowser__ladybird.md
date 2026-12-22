---
schema: 1
depot: LadybirdBrowser/ladybird
source_readme_sha: 7c1ae5c05623170e
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: surveiller
---

# LadybirdBrowser/ladybird

> **Navigateur web indépendant** avec son propre moteur, en pré-alpha, réservé aux développeurs.

## Le problème
Le web repose sur très peu de moteurs de rendu, ce qui concentre les décisions.

## Ce que ça fait vraiment
Architecture multiprocessus : interface, un processus de rendu isolé par onglet, décodage d'images et réseau séparés.
Bibliothèques propres héritées de SerenityOS : rendu web, JavaScript, WebAssembly, TLS, graphismes.

## Comment c'est branché
```mermaid
flowchart TD
  ui["Application.cpp"] --> webcontent["WebContent"]
  webcontent --> request["RequestServer"]
  webcontent --> decoder["ImageDecoder"]
  webcontent --> libweb["LibWeb"]
  libweb --> libjs["LibJS"]
  webcontent --> compositor["Compositor"]
```

## Essayer
Aucune commande documentée dans le README : voir les instructions de compilation.

## Coût et pièges
Gratuit sous BSD-2-Clause. Il faut compiler soi-même ; Linux, macOS ou Windows via WSL2.

## Ce que ce n'est pas
Pas un navigateur utilisable au quotidien, ni un outil d'automatisation ou de scraping.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À suivre de loin par intérêt technique ; rien à brancher dans un projet data tant qu'il est en pré-alpha.

