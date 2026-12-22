---
schema: 1
depot: ekzhang/bore
source_readme_sha: 963871fb64e20f0d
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

# ekzhang/bore

> **Tunnel TCP minimal en Rust** pour exposer un port local derrière un NAT.

## Le problème
Montrer un service local à un collègue ou recevoir un webhook est bloqué par le NAT et le pare-feu.

## Ce que ça fait vraiment
`bore local` ouvre un port public sur un serveur et relaie chaque connexion vers le port local.
On peut utiliser l'instance publique `bore.pub` ou lancer son propre `bore server`.
Un secret optionnel authentifie le client par défi HMAC.
L'auteur annonce environ 400 lignes de Rust asynchrone.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.rs"] --> cli["src/client.rs"]
  main --> srv["src/server.rs"]
  cli --> shared["src/shared.rs"]
  srv --> shared
  cli --> auth["src/auth.rs"]
  srv --> auth
```

## Essayer
```bash
cargo install bore-cli
bore local 8000 --to bore.pub
bore server --secret my_secret_string
```

## Coût et pièges
Gratuit ; des binaires, Homebrew et une image Docker évitent d'installer Rust. Port de contrôle 7835.
Le secret ne sert qu'à la poignée de main : le trafic n'est pas chiffré par défaut.

## Ce que ce n'est pas
Pas un VPN ni un proxy HTTPS : du TCP brut, sans TLS ni nom de domaine.
Exposer un notebook ou une base sur `bore.pub` le rend joignable par quiconque trouve le port.

## Alternatives
- localtunnel : cité comme comparable, orienté exposition web.
- ngrok : cité comme comparable, service hébergé plus complet.

## Pour toi
À garder sous la main : pratique pour exposer une démo de modèle ou un webhook en quelques secondes, à condition que l'application protège elle-même ses données.

