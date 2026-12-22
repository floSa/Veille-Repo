---
schema: 1
depot: wailsapp/wails
source_readme_sha: a3faa4cf2f382d43
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# wailsapp/wails

> **Framework de bureau** associant un backend Go et une interface web en un seul binaire.

## Le problème
Donner une interface à un programme Go impose sinon un serveur web ouvert dans un navigateur.

## Ce que ça fait vraiment
Emballe code Go et frontend dans un binaire qui utilise le moteur de rendu du système.
Appels Go depuis JavaScript avec types TypeScript générés.
Menus et dialogues natifs, CLI de création et de compilation.

## Comment c'est branché
```mermaid
flowchart TD
  C["v2/cmd"] --> P2["v2/pkg"]
  P2 --> I2["v2/internal"]
  E["v3/examples"] --> P3["v3/pkg"]
  P3 --> I3["v3/internal"]
  W["website/docs"] --> P2
  M["docs/mpress"] --> P3
```

## Essayer
```bash
go install github.com/wailsapp/wails/v2/cmd/wails@latest
go install github.com/wailsapp/wails/v3/cmd/wails3@latest
```

## Coût et pièges
Gratuit. Go est requis. La v3 est en bêta ; la v2 est la version stable.

## Ce que ce n'est pas
Pas un Electron complet : pas de navigateur embarqué, donc le rendu dépend de celui du système.

## Alternatives
Electron : évoqué par le README, sans lien de dépôt.

## Pour toi
Ignorer : pertinent pour des développeurs Go, pas pour un travail data en Python.

