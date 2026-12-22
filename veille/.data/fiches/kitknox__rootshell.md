---
schema: 1
depot: kitknox/rootshell
source_readme_sha: cca23fea830df52b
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

# kitknox/rootshell

> **Terminal SSH pour appareils Apple**, avec suivi des agents de code et des commandes longues.

## Le problème
Surveiller depuis un téléphone des sessions distantes et des agents qui attendent une réponse est pénible.

## Ce que ça fait vraiment
Terminal à rendu GPU via libghostty, SSH natif, Mosh et tssh, contrôle tmux et herdr.
Une boîte de réception détecte Claude Code ou Codex et envoie des notifications chiffrées.
Il ajoute VPN par SSH, gestion de fichiers, Kubernetes, fournisseurs cloud et un agent IA.

## Comment c'est branché
```mermaid
flowchart TD
  APP["RootShellApp.swift"] --> SES["TerminalSessionController.swift"]
  SES --> TERM["Ghostty.swift"]
  SES --> TMUX["TmuxController.swift"]
  SES --> ATT["AgentAttentionCenter.swift"]
  AI["AIAgentExecutor.swift"] --> PROV["AIProvider.swift"]
  CLI["rootshell-notify"] --> PUSH["PushAPIClient.swift"]
```

## Essayer
```bash
brew tap kitknox/rootshell
brew install --cask rootshell
```

## Coût et pièges
Application gratuite ; l'agent IA et la voix consomment tes clés chez les fournisseurs.
Certaines fonctions sont en bêta ou réservées au macOS hors bac à sable.

## Ce que ce n'est pas
Ce n'est pas disponible sous Linux, Windows ou Android.
Ce n'est pas un agent de code : il suit ceux qui tournent ailleurs.

## Alternatives
Aucune nommée comme remplacement dans le README.

## Pour toi
À surveiller si tu as un iPad ou un iPhone, car suivre des agents et des jobs à distance est utile.

