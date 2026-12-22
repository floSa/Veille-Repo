---
schema: 1
depot: libp2p/go-libp2p
source_readme_sha: 2ed20efc9b461cd2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# libp2p/go-libp2p

> **Pile réseau pair à pair en Go**, pour les développeurs d'applications décentralisées.

## Le problème
Construire un système pair à pair impose de gérer soi-même transports, chiffrement, multiplexage et protocoles.

## Ce que ça fait vraiment
Construit un hôte configurable à partir d'options.
Sépare transports, sécurité et protocoles, pour n'utiliser que le nécessaire.
Interfaces communes dans `core`, exemples fournis et tableaux de bord Grafana.
Utilisé par Kubo, Lotus ou Prysm.

## Comment c'est branché
```mermaid
flowchart TD
  OPT["options.go"] --> LP["libp2p.go"]
  LP --> CFG["config"]
  CFG --> HOST["p2p host"]
  HOST --> NET["p2p net"]
  NET --> TR["p2p transport"]
  NET --> SEC["p2p security"]
  HOST --> CORE["core"]
```

## Essayer
```bash
import "github.com/libp2p/go-libp2p"
```
C'est la seule instruction du README : une ligne d'import Go, pas une commande shell.

## Coût et pièges
Gratuit (MIT). Besoin d'un projet Go. Les contributions assistées par IA doivent être déclarées dans la pull request.

## Ce que ce n'est pas
Ce n'est pas un réseau ni un service déjà en marche : c'est une boîte à briques.
Le README ne fournit pas de tutoriel ; il renvoie au dossier d'exemples.

## Alternatives
- js-libp2p : la même pile en JavaScript.
- rust-libp2p : la même pile en Rust.

## Pour toi
Ignorer : brique réseau pour systèmes décentralisés, rarement utile en data ou MLOps.

