---
schema: 1
depot: egoist/kero
source_readme_sha: cf5ee91a36d5df02
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# egoist/kero

> **Terminal pour agents de code**, qui garde les sessions vivantes et affiche leur état.

## Le problème
Faire tourner plusieurs agents en parallèle oblige à surveiller des fenêtres et perd les sessions à la fermeture.

## Ce que ça fait vraiment
Les sessions tournent dans un démon `kerod` qui survit à la fermeture de l'application.
Une barre latérale les groupe par projet avec leur état : au travail, en attente, terminé, en erreur.
La CLI `kero` permet à un agent de créer, piloter et lire des sessions, y compris sur des hôtes distants par SSH ou Tailscale. Rendu par libghostty.

## Comment c'est branché
```mermaid
flowchart TD
  ui["app.go"] --> client["internal/client"]
  cli["internal/cli"] --> client
  client --> daemon["internal/daemon/daemon.go"]
  daemon --> session["session.go"]
  daemon --> wt["worktree.go"]
  session --> detect["internal/detect"]
  remote["cmd/kero-server"] --> daemon
```

## Essayer
```bash
kero new -n fix-login -- claude
curl -fsSL https://github.com/egoist/kero/releases/latest/download/install-server.sh | sh
```
La seconde installe le serveur sur une machine distante.

## Coût et pièges
Gratuit ; les agents lancés (Claude Code, Codex) gardent leur propre facturation.
L'installation distante exécute un script téléchargé : le lire avant.

## Ce que ce n'est pas
Ce n'est pas un agent ni un orchestrateur de tâches : c'est le terminal qui les héberge.
Projet de juillet 2026, encore jeune.

## Alternatives
- Rex : terminal et multiplexeur natif de Mitchell Hashimoto avec sessions persistantes.
- Herdr : multiplexeur en terminal avec détection d'état des agents.

## Pour toi
À tester si tu lances plusieurs agents de code sur une machine distante, car il répond au suivi d'état et à la persistance.

