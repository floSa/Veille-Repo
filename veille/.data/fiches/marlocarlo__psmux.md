---
schema: 1
depot: marlocarlo/psmux
source_readme_sha: f2b00bf2fdc88f59
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# marlocarlo/psmux

> Multiplexeur de terminal natif Windows compatible avec les commandes et la configuration tmux.

## Le problème
Windows n'a pas de tmux natif. Il faut passer par WSL ou Cygwin pour garder des sessions et découper l'écran.

## Ce que ça fait vraiment
Écrit en Rust sur ConPTY, il gère sessions persistantes, fenêtres, volets et souris. Il lit `.tmux.conf`, les thèmes tmux et plus de 90 commandes. Les équipes d'agents Claude Code s'affichent dans des volets. Il s'installe aussi sous les noms `tmux` et `pmux`.

## Comment c'est branché
```mermaid
flowchart TD
  C["src/cli.rs"] --> CL["src/client.rs"]
  CL --> S["src/server"]
  S --> V["crates/vt100-psmux"]
  S --> P["crates/portable-pty-psmux"]
  T["tests-rs"] --> S
```

## Essayer
```powershell
winget install psmux
psmux new-session -s work
psmux attach -t work
```

## Coût et pièges
Gratuit ; Windows 10 ou 11, PowerShell 7 recommandé. L'alias `tmux` peut masquer une autre installation.

## Ce que ce n'est pas
Ce n'est pas tmux lui-même : la compatibilité suit sa propre matrice. Inutile sous Linux et WSL.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer ici : même projet que psmux/psmux, dont la fiche fait référence.

