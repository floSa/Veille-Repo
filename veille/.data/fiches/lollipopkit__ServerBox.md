---
schema: 1
depot: lollipopkit/ServerBox
source_readme_sha: c04f1ceadd131d33
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# lollipopkit/ServerBox

> Application Flutter et Rust pour surveiller des serveurs Linux, Unix et Windows et les administrer.

## Le problème
Suivre l'état de plusieurs serveurs et ouvrir un terminal ou un gestionnaire de fichiers depuis un téléphone ou un poste exige plusieurs outils séparés.

## Ce que ça fait vraiment
Graphiques CPU, mémoire, disques, réseau et GPU en direct. Terminal SSH ou Mosh, SFTP, Docker et Podman, machines virtuelles Proxmox et libvirt. Un agent IA intégré et un serveur MCP permettent à un client externe d'atteindre les serveurs gérés. Un démon optionnel, le Monitor, fournit alertes push, widgets et historique application fermée.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  APP["Application Flutter + Rust"] -->|SSH / Mosh| SRV["Serveurs"]
  APP -->|HTTP| MON["ServerBox Monitor"]
  MON --> SRV
  MON --> ALR["Alertes, widgets, web panel"]
  APP --> AG["Agent IA + serveur MCP"]
```

## Essayer
```bash
brew install --cask server-box
winget install lollipopkit.serverbox
npx skills add lollipopkit/ServerBox
```

## Coût et pièges
Gratuit. Le Monitor est à installer sur chaque serveur pour les alertes et les widgets. Les builds iOS GitHub ne sont pas signés. L'agent IA envoie des prompts au fournisseur de modèle que tu choisis (secrets masqués avant envoi, selon le README).

## Ce que ce n'est pas
Ce n'est pas une plateforme d'observabilité à l'échelle d'une flotte : c'est un client personnel. Licence AGPL : à regarder avant toute redistribution.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique pour garder un œil sur quelques machines d'entraînement ou d'inférence depuis un téléphone, mais ce n'est pas un outil MLOps.

