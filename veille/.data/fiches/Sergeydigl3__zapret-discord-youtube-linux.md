---
schema: 1
depot: Sergeydigl3/zapret-discord-youtube-linux
source_readme_sha: e5ddae918bc06049
ecrite_le: 2026-12-23
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# Sergeydigl3/zapret-discord-youtube-linux

> **Scripts Bash qui installent zapret sous Linux pour contourner le ralentissement de YouTube.**

## Le problème
Quand un fournisseur d'accès ralentit ou filtre YouTube par inspection des paquets, configurer zapret à la main sous Linux demande de choisir une stratégie, d'écrire des règles nftables et de créer un service.

## Ce que ça fait vraiment
Le script `service.sh` télécharge le binaire `nfqws` et les stratégies de Flowseal à des versions fixées, puis lance la stratégie choisie sur une interface réseau.
Il applique les règles nftables, lit `conf.env` et installe un service pour systemd, OpenRC, runit, s6 ou dinit.
Des scripts `auto_tune` essaient les stratégies une à une et notent celles qui donnent accès aux domaines testés.
C'est un adaptateur : la technique vient de zapret et de Flowseal.

## Comment c'est branché
```mermaid
flowchart TD
    U["Utilisateur"] --> S["service.sh"]
    S --> D["Stratégies Flowseal et nfqws téléchargés"]
    C["conf.env"] --> S
    S --> N["nftables"]
    S --> Q["nfqws"]
    S --> I["Service système"]
    I --> Q
```

## Essayer
```bash
git clone https://github.com/Sergeydigl3/zapret-discord-youtube-linux.git
cd zapret-discord-youtube-linux
./service.sh download-deps --default
./service.sh
```

## Coût et pièges
Gratuit, mais fonctionne uniquement avec nftables et demande les droits administrateur. `setup-permissions` ajoute une règle sans mot de passe pour nft et nfqws, à peser avant de l'activer.
Aucune licence déclarée. La légalité du contournement dépend du pays.

## Ce que ce n'est pas
Ni un VPN ni un outil d'anonymat : le trafic n'est pas chiffré ni relayé.
Aucune garantie de déblocage ; le réglage automatique est annoncé comme expérimental.

## Alternatives
- Version de Snowy-Fluffy : autre adaptation tierce signalée par le README.

## Pour toi
À ignorer pour un profil data ou IA : c'est un réglage réseau propre à un contexte de filtrage, sans apport pour ton travail.

