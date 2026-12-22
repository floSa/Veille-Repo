---
schema: 1
depot: psmux/psmux
source_readme_sha: f2b00bf2fdc88f59
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# psmux/psmux

> Multiplexeur de terminal natif Windows, compatible tmux, pour développeurs et agents en terminal.

## Le problème
Sous Windows sans WSL, fermer le terminal tue les processus. Aucun découpage à la tmux n'existe nativement.

## Ce que ça fait vraiment
Un client dialogue avec un serveur de sessions qui ouvre un ConPTY par volet. Il reprend la syntaxe tmux, `.tmux.conf`, les thèmes et les scripts d'automatisation. Claude Code y place ses agents équipiers dans des volets séparés.

## Comment c'est branché
```mermaid
flowchart TD
  C["src/cli.rs"] --> CL["src/client.rs"]
  CL --> S["src/server"]
  S --> V["crates/vt100-psmux"]
  S --> P["crates/portable-pty-psmux"]
  K["scripts"] --> L["choco-pkg et scoop"]
```

## Essayer
```powershell
cargo install psmux
psmux new-session -s work
psmux ls
claude
```

## Coût et pièges
Gratuit ; Windows 10 ou 11. L'image Docker de compilation expose SSH avec un mot de passe d'exemple à changer.

## Ce que ce n'est pas
Ce n'est pas un portage de tmux ni un émulateur de terminal. Il n'apporte rien sous Linux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : pratique pour des entraînements ou des agents longs sur un poste Windows hors WSL.

