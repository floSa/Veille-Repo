---
schema: 1
depot: fujiapple852/trippy
source_readme_sha: a6b31dbabcf984f5
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# fujiapple852/trippy

> **Outil de diagnostic réseau en Rust combinant traceroute et ping en interface terminal.**

## Le problème
Ping et traceroute pris séparément ne montrent pas où les pertes et la latence apparaissent dans le temps.

## Ce que ça fait vraiment
Envoie des sondes répétées et affiche l'état de chaque saut dans un écran interactif, ou produit des rapports comme du JSON. Fonctionne sur Linux, BSD, macOS et Windows.

## Comment c'est branché
```mermaid
flowchart TD
  app["app.rs"] --> builder["builder.rs"]
  builder --> tracer["tracer.rs"]
  tracer --> strat["strategy.rs"]
  strat --> sock["net/socket.rs"]
  tracer --> state["state.rs"]
  state --> tui["tui_app.rs"]
  state --> json["report/json.rs"]
```

## Essayer
```bash
cargo install trippy --locked
sudo trip example.com
docker run -it fujiapple/trippy
```

## Coût et pièges
Droits élevés nécessaires par défaut ; un guide explique comment s'en passer. Le pare-feu Windows doit laisser passer l'ICMP.

## Ce que ce n'est pas
Pas une supervision continue ni un analyseur de paquets.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile à avoir sous la main pour déboguer une latence entre services, avec un export JSON pour garder une trace.

