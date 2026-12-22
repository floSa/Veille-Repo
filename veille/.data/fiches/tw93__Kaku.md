---
schema: 1
depot: tw93/Kaku
source_readme_sha: f8b9845591c7f00d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# tw93/Kaku

> **Terminal macOS** préconfiguré, dérivé de WezTerm, pensé pour coder avec des agents.

## Le problème
Régler polices, thèmes, shell et raccourcis d'un terminal prend du temps, et on perd de vue ses agents en cours.

## Ce que ça fait vraiment
Onglets et panneaux restaurés à la réouverture, indication de l'agent actif et notification de Claude Code, assistant IA facultatif avec ton propre service, accès distant par navigateur, outils shell intégrés et configuration Lua.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["kaku/src CLI et IA"] --> CFG["config/src"]
  GUI["kaku-gui/src"] --> MUX["mux/src"]
  GUI --> FONT["wezterm-font"]
  MUX --> TERM["term/src"]
  TERM --> TW["termwiz/src"]
  REM["kaku-remote"] --> MUX
```

## Essayer
```bash
brew install --cask kaku
kaku init
kaku --version
```

## Coût et pièges
Gratuit. L'assistant utilise ta propre clé ou ton service, à ta charge. `kaku remote` ouvre un accès à ta machine : protéger le lien.

## Ce que ce n'est pas
Ce n'est disponible ni sur Linux ni sur Windows. Il ne fournit aucun modèle d'IA.

## Alternatives
Le README cite iTerm2, Warp, Ghostty et WezTerm sans donner de dépôt.

## Pour toi
À essayer si tu travailles sur Mac avec plusieurs agents en parallèle ; sans objet sur ton poste Linux sous WSL.

