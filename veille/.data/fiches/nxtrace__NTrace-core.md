---
schema: 1
depot: nxtrace/NTrace-core
source_readme_sha: 8a2c1fd4c8ada9ac
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# nxtrace/NTrace-core

> **Outil de traceroute et MTR en Go qui géolocalise chaque saut, en terminal ou web.**

## Le problème
Traceroute donne des adresses brutes : on ne voit ni où passe le trafic ni chez quel opérateur il se dégrade.

## Ce que ça fait vraiment
Sonde en ICMP, TCP ou UDP, en IPv4 et IPv6, annote les sauts avec leur géolocalisation, offre un mode MTR, des sorties JSON et brute, une interface web avec MCP et un diagnostic `--doctor`. Trois variantes de binaire.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.go"] --> cmd["cmd/"]
  cmd --> trace["trace/trace.go"]
  trace --> sock["trace/internal"]
  trace --> geo["ipgeo/ipgeo.go"]
  trace --> print["printer/"]
  cmd --> server["server/server.go"]
  trace --> rep["reporter/reporter.go"]
```

## Essayer
```bash
brew install nexttrace
nexttrace 1.0.0.1
nexttrace --tcp --port 443 2001:4860:4860::8888
nexttrace --doctor example.com
```

## Coût et pièges
La géolocalisation appelle des API externes. Sous Windows, TCP et UDP demandent les droits administrateur et WinDivert, support annoncé expérimental. GPL-3.0.

## Ce que ce n'est pas
Pas un superviseur réseau continu. Le mode par défaut passera au MTR, pas avant 2027 : forcer `--traceroute` dans les scripts.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile pour diagnostiquer une latence vers un point de service ou un stockage distant, avec une sortie JSON exploitable.

