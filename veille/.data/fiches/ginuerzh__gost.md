---
schema: 1
depot: ginuerzh/gost
source_readme_sha: f2d127f7251e2d88
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ginuerzh/gost

> **Tunnel et proxy en Go** chaînant plusieurs protocoles, pour administrateurs réseau.

## Le problème
Relayer du trafic à travers plusieurs proxys et protocoles exige sinon d'empiler des outils distincts.

## Ce que ça fait vraiment
Écoute sur plusieurs ports en HTTP, SOCKS4/5, Shadowsocks et autres, et relaie vers une chaîne de proxys.
Gère la redirection de ports TCP et UDP, locale et distante, et le proxy transparent.
Les canaux peuvent passer par TLS, HTTP/2, QUIC, KCP, SSH ou obfs4.
Des règles de contournement, d'authentification et de résolution DNS s'appliquent.

## Comment c'est branché
```mermaid
flowchart TD
  MN["cmd/gost/main.go"] --> RO["cmd/gost/route.go"]
  RO --> SV["server.go"]
  SV --> HA["handler.go"]
  HA --> CH["chain.go"]
  CH --> SE["selector.go"]
  HA --> AU["auth.go et bypass.go"]
```

## Essayer
```bash
docker run --rm ginuerzh/gost -V
brew install gost
gost -L=:8080
gost -L=:8080 -F=192.168.1.1:8081
```

## Coût et pièges
Gratuit. Le README est en chinois. Ouvrir un proxy sans authentification l'expose à tous ; vérifier la politique réseau de l'employeur.

## Ce que ce n'est pas
Pas le projet actif : il est en maintenance, remplacé par go-gost/gost.
Aucune nouvelle fonctionnalité n'y sera ajoutée.

## Alternatives
- go-gost/gost : le successeur officiel, où se fait le développement.

## Pour toi
À ignorer, car le dépôt est gelé au profit de go-gost/gost ; pour une simple redirection vers un serveur de calcul, SSH suffit.

