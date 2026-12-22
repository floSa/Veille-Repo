---
schema: 1
depot: cbeuw/Cloak
source_readme_sha: b584fbe609a9a7ea
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# cbeuw/Cloak

> Transport enfichable qui fait ressembler un trafic proxy à de la navigation web, contre la censure.

## Le problème
Les outils comme OpenVPN ont des empreintes réseau nettes, faciles à filtrer par un censeur.

## Ce que ça fait vraiment
S'ajoute devant Shadowsocks, OpenVPN ou Tor ; le serveur ressemble à un site web ordinaire, y compris sous sondage.
Multiplexe sur plusieurs connexions TCP, gère plusieurs utilisateurs avec quotas.
Peut passer par un CDN.

## Comment c'est branché
```mermaid
flowchart TD
  C1["ck-client.go"] --> C3["client/auth.go"]
  C3 --> M1["multiplex/session.go"]
  M1 --> M3["switchboard.go"]
  S1["ck-server.go"] --> S2["dispatcher.go"]
  M3 --> S2
  S2 --> S4["usermanager"]
```

## Essayer
```bash
git clone https://github.com/cbeuw/Cloak
cd Cloak
go get ./...
make
```

## Coût et pièges
Gratuit, GPL-3.0. Il faut un serveur à vous et un proxy sous-jacent ; ne laisser le chiffrement à `plain` que si ce proxy chiffre et authentifie déjà.

## Ce que ce n'est pas
Pas un proxy autonome.
Pas une garantie de sécurité du transport, le chiffrement vise surtout à masquer les empreintes.

## Alternatives
GoQuiet est cité comme comportement comparable, sans dépôt donné.

## Pour toi
À ignorer : réseau anti-censure, utile à un besoin personnel précis, pas à la data.

