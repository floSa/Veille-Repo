---
schema: 1
depot: hoaxisr/awg-manager
source_readme_sha: c295ee92d639704c
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# hoaxisr/awg-manager

> **Interface web de tunnels AmneziaWG** et sing-box pour routeurs Keenetic.

## Le problème
Configurer des tunnels sur ces routeurs passe sinon par la ligne de commande.

## Ce que ça fait vraiment
Gestion des tunnels et des pairs, test de débit, graphes de trafic, routage DNS.
Un frontend embarqué dans un binaire Go pilote tunnels, sing-box et routeur.
Un serveur MCP optionnel ouvre l'accès à des agents IA.

## Comment c'est branché
```mermaid
flowchart TD
  FE["frontend/src"] --> CMD["cmd/awg-manager"]
  CMD --> API["internal/api"]
  API --> TUN["internal/tunnel"]
  API --> SB["internal/singbox"]
  API --> ND["internal/ndms"]
  TUN --> KM["kmod/amneziawg"]
```

## Essayer
```bash
opkg update && opkg upgrade
wget -qO- http://repo.hoaxisr.ru/install.sh | sh
opkg remove awg-manager
```

## Coût et pièges
Routeur Keenetic avec Entware. Le script principal se télécharge en HTTP sans chiffrement.
La clé MCP permet d'exporter les clés privées de tous les tunnels.

## Ce que ce n'est pas
Ce n'est pas un produit d'Amnezia ni de SagerNet.
L'auteur le dit en bêta permanente.

## Alternatives
- amneziawg-installer : pour monter un serveur AmneziaWG.
- docker-amneziawg : serveur en image Docker.

## Pour toi
À ignorer sans routeur Keenetic ; l'exposition MCP reste un cas d'école sur les droits donnés aux agents.

