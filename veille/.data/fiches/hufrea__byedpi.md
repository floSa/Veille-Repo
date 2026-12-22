---
schema: 1
depot: hufrea/byedpi
source_readme_sha: 628eabe0c603ac12
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# hufrea/byedpi

> Proxy SOCKS local contre le filtrage par inspection de paquets, pour réseaux censurés.

## Le problème
Des équipements d'inspection bloquent certains sites en lisant le début des connexions.

## Ce que ça fait vraiment
Écoute en SOCKS en local et modifie les premiers paquets sortants : découpage, désordre, faux paquets.
Bascule automatiquement de stratégie en cas de coupure ou de redirection.
Peut se limiter à des domaines, adresses, ports ou protocoles.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.c"] --> PRX["proxy.c"]
  PRX --> EV["conev.c"]
  PRX --> DS["desync.c"]
  DS --> PK["packets.c"]
  DS --> EXT["extend.c"]
```

## Essayer
```bash
make
ciadpi --disorder 1 --auto=torst --tlsrec 1+s
```

## Coût et pièges
Gratuit ; réglages à tâtonner selon le fournisseur et le système. Documentation principalement en russe.
Contourner un filtrage peut enfreindre la loi ou la charte du réseau utilisé.

## Ce que ce n'est pas
Pas un VPN : ni chiffrement ni anonymat ajoutés.
Certaines techniques perturbent des équipements intermédiaires.

## Alternatives
bol-van/zapret, cité comme source d'idées sur le même sujet.

## Pour toi
À ignorer : contournement réseau sans rapport avec ton métier et risqué sur un réseau d'entreprise.

