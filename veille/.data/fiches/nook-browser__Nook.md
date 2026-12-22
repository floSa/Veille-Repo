---
schema: 1
depot: nook-browser/Nook
source_readme_sha: 76346562319117c6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# nook-browser/Nook

> **Navigateur macOS** minimaliste à barre latérale, pour qui préfère les onglets verticaux.

## Le problème
Les barres d'onglets horizontales débordent vite et l'habillage du navigateur prend de la place au contenu.

## Ce que ça fait vraiment
Navigateur WebKit en Swift avec onglets verticaux, espaces, blocage de contenu, extensions, retouches de sites et palette de commandes. Il propose aussi un chat IA, un tri d'onglets local (MLX) et un serveur MCP pour piloter l'application depuis un agent de code.

## Comment c'est branché
```mermaid
flowchart TD
  A["NookApp.swift"] --> B["BrowserManager.swift"]
  B --> C["TabsController.swift"]
  C --> D["TabStore.swift"]
  C --> E["PageSession.swift"]
  E --> F["ContentBlockerManager.swift"]
  B -.-> G["AIManager"]
  H["DevMCPServer"] -.-> B
```

## Essayer
```bash
git clone https://github.com/nook-browser/Nook.git
cd Nook
open Nook.xcodeproj
```

## Coût et pièges
Apple Silicon uniquement, macOS 15.6 et Xcode 26 pour compiler, avec ta propre équipe de signature. Les fonctions IA sur l'appareil exigent macOS 26 et Apple Intelligence. Le développement a repris en septembre 2026 sous un nouveau mainteneur.

## Ce que ce n'est pas
Pas multiplateforme : ni Windows, ni Linux, ni Intel. Le portage iOS est seulement prévu. La reprise récente invite à vérifier le rythme des correctifs de sécurité.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : un navigateur Mac de plus, sauf curiosité pour le serveur MCP de pilotage, qui sert surtout au développement de l'application.

