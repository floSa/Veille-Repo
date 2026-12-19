---
schema: 1
depot: sun168567/cc-desk-tunnel
source_readme_sha: 84ac4b81831e326b
ecrite_le: 2026-12-19
nature: outil
deploiement: docker
prerequis: [Docker, service tiers]
cout: payant
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# sun168567/cc-desk-tunnel

> Fait tourner Claude Code sur ton serveur et l'utilise comme exécutant sur toutes tes machines via un tunnel.

## Le problème
Claude Code installé sur chaque ordinateur disperse sessions, mémoire et identifiants, et les machines internes sans IP publique sont difficiles à atteindre.

## Ce que ça fait vraiment
Un serveur Docker garde sessions, contexte et compte Claude. Chaque ordinateur ouvre un tunnel WSS sortant ; Claude y lit des fichiers et lance des commandes via SSH. Clients graphique et terminal (`ccdt`), accès navigateur et mobile en option. Couche posée sur le Claude Code officiel.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Client graphique / ccdt] --> B[apps/server Docker]
  B --> C[Claude Code officiel]
  A -->|WSS sortant| B
  B -->|SSH dans le tunnel| D[Ordinateurs connectés]
  E[packages/protocol] --- A
  E --- B
```

## Essayer
```bash
sudo bash -c "$(curl -fsSL https://github.com/sun168567/cc-desk-tunnel/releases/latest/download/install.sh)"
sudo cc-desk-tunnel status
sudo cc-desk-tunnel logs
```

## Coût et pièges
Serveur Linux avec Docker et un port TCP ouvert (8787). Abonnement Claude ou clé d'API facturée à l'usage ; le README signale une consommation du quota 5 h environ double via l'Agent SDK. Le serveur peut exécuter des commandes sur toutes les machines liées.

## Ce que ce n'est pas
Pas un bac à sable ni une garantie pour ton compte Claude : le README le dit. Code principalement écrit par IA, sans audit de sécurité. Usage mono-utilisateur. Documentation surtout en chinois.

## Alternatives
- Claude Code en local : plus simple et moins de latence avec une seule machine, selon le README.

## Pour toi
À surveiller : l'architecture agent central et machines comme « mains » est instructive, mais le risque de sécurité (exécution à distance généralisée, mainteneur unique) interdit un usage sérieux.

