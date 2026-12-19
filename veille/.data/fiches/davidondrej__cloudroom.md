---
schema: 1
depot: davidondrej/cloudroom
source_readme_sha: b6d7997810ff7358
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [télémétrie, mainteneur unique]
verdict: surveiller
---

# davidondrej/cloudroom

> Application bureau et service Rust qui exécutent n'importe quel agent de code en sandbox cloud.

## Le problème
Les agents de code en ligne de commande s'arrêtent quand l'ordinateur dort, et chaque éditeur n'héberge que son propre agent.

## Ce que ça fait vraiment
Chaque fil de discussion cloud a son sandbox et sa branche Git. Le cœur Rust garde l'historique natif de chaque harnais (7 harnais, 4 protocoles) : une session peut passer du Mac au cloud (« Teleport »). Auto-hébergeable sur Ubuntu 24.04.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["gui/ (app)"] --> B["core/ (Rust)"]
  B --> C["Sandbox par thread"]
  C --> D["Harnais : Claude Code, Codex, Pi, OpenCode"]
  B --> E["Historique enregistré"]
```

## Essayer
```bash
curl -fsSL https://cloudroom.dev/install.sh -o install.sh
sudo bash install.sh
# build du cœur :
cd core
cargo build --locked --release
cargo test --locked --all-targets
```

## Coût et pièges
Rust 1.89+ pour compiler. Les harnais gardent leur propre login ou API. Offre hébergée sur cloudroom.dev : tarifs non documentés. L'app envoie des statistiques d'usage (désactivables : `CLOUDROOM_TELEMETRY=false` ou `DO_NOT_TRACK=1`).

## Ce que ce n'est pas
Pas un nouvel agent : il enveloppe des agents existants. Les agents tournent sans demande d'approbation : un utilisateur de confiance par machine.

## Alternatives
Claude Code on the web (Claude Code seulement) et Codex cloud (Codex seulement), cités dans le README.

## Pour toi
À surveiller : utile pour lancer des agents longs hors de ton poste, mais projet récent d'une seule personne et agents sans garde-fous d'approbation.

